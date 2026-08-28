# 内核模块

`kernel/src/` 下的模块一览(架构隔离层在 `kernel/src/arch/`)。

| 模块 | 职责 |
|---|---|
| `main.rs` | 入口 + 启动顺序(依赖关系见注释) |
| `board.rs` | 板级平台参数(FDT 运行时推导,回退 QEMU 默认值) |
| `cpu.rs` | CPU 能力检测与 ISA 诊断(RVA23 P1 + D17:驱动 SSTC/SBI 定时器选择) |
| `fdt.rs` | FDT 最小解析器(RAM/UART/定时器频率/保留区/ISA 字符串) |
| `entry.S` | `_start`:SIE 清零/gp 初始化/副核停车/清 BSS/设栈/早期 trap stub |
| `logger.rs` | 分级日志(error/warn/info/debug/trace + tick) |
| `panic.rs` | panic:位置/消息/CPU dump/栈水位/双 panic 保护 |
| `process.rs` | 进程与每进程独立地址空间(M2 T1.5:id → satp 根表)+ 简化能力表(T2a:grant_cap/cap_target,MAX_CAPS=8) |
| `ipc.rs` | 同步 IPC(M2 T2a/T2b:寄存器消息 5 字 + 阻塞配对 PendingSend/PendingRecv + 能力授权,未授权 → -errno;NoPeer 阻塞前登记 PIP 捐赠) |
| `uart.rs` | NS16550 驱动(DLAB 陷阱 + MMIO fence + 有界发送) |
| `sbi.rs` | SBI 调用封装(ecall:TIME 扩展定时器回退) |
| `mem.rs` | buddy 物理内存分配器(order 0-12 + FDT 保留区刻蚀) |
| `mmu.rs` | Sv39 页表 + 内核身份映射(段级权限拆分)+ M2 用户映射(map_user_page,物理页范围校验)+ 每进程根表(create_user_root/switch_root/is_mapped) |
| `heap.rs` | 内核堆(slab 16B..2KB + buddy 页路径,#[global_allocator]) |
| `sched.rs` | 线程调度器(协作+抢占/时间片/优先级/idle/退出,含 spawn_user 用户线程 + 每进程 satp 切换 + IPC 阻塞/唤醒 + D22 woken 抢占 + T2b PIP 捐赠表/有效优先级) |
| `syscall.rs` | 用户态系统调用分发(M2 T1/T2a:a7 传号、a0 返回,GET_TICKS/EXIT/IPC_SEND/IPC_RECV) |
| `sync.rs` | 同步原语(IRQ 安全 SpinLock/阻塞式 Mutex/Condvar) |
| `arch/riscv64.rs` | 架构实现(陷阱处理/定时器 SSTC+SBI 双路径/context_switch/frame_restore) |
| `arch/riscv64.S` | 陷阱向量/context_switch/frame_restore/cpu_state 汇编 |
| `arch/riscv64.rs` 定时器 | D17:`arm_timer` 按能力选 stimecmp 或 SBI;`USE_SSTC` 标志;enable_timer 首次 SBI |

## 关键技术点

- **恢复机制双协议**:`ctx_valid`(协作保存点)/ `frame_valid`(抢占帧),互斥;协作路径接受任一有效,`do_switch` 按机制分发(context_switch / frame_restore)
- **定时器(D17)**:首次经 SBI set_timer(通用),FDT `riscv,isa` 检 `sstc` 后切 stimecmp 直写;deadline 递增无漂移 + 追赶防风暴;SBI 失败一次性告警
- **优先级抢占**:3 级(HIGH/MED/LOW),MED-2 即时抢占(不等时间片);woken 线程抢占登记 D22
- **丢失唤醒防护**:`woken` 标志,`block_current` 唯一消费(抢占路径由 woken 分支,阻塞路径由醒来路径)
- **M2 前置**:`mem::alloc_pages_zeroed`(用户页清零 D10)、`mmu::map_user_page`
  (U 位/拒绝覆盖/参数 + **物理页范围校验**)、线程 TCB 槽复用
- **M2 T1.5 每进程地址空间**:每进程独立 Sv39 根表(复制内核区,S 权限 U=0),
  `do_switch`/`on_tick` 按线程 `root` 字段切 satp(`switch_root` 相同则 no-op);
  用户栈下 4KB 守护页(D20);双进程同 VA 隔离测试过
- **M2 T2a 同步 IPC**:`ipc_send(3)`/`ipc_recv(4)` 寄存器消息(5 字 a1-a5);
  `PendingSend`/`PendingRecv` FIFO 先到先配;配对唤醒经
  `ipc_wake_with_msg` 写帧(a0=0、消息、sepc+4);未配对经
  `block_user_from_trap` 阻塞(帧复制入 TCB,frame_valid=true)。能力表
  (grant_cap/cap_target)解析目标,未授权 → `-EACCES`/`-EINVAL` 负 errno
  不阻塞。锁序:TABLE → IPC → SCHED,IPC 锁先释放再取 SCHED。
- **M2 T2a D22 woken 抢占**:`on_tick`/`pick_next(false)` 候选谓词放宽为
  `frame_valid || (ctx_valid && woken)`;被唤醒 ctx 线程经 `expand_ctx_to_frame`
  展开为 S 模式帧(sepc=ctx.ra、SPP=1)再 frame_restore;IPC 阻塞唤醒后即可
  抢占忙循环,为优先级继承(T2b)打底。
- **M2 T2b 优先级继承(PIP)**:`Donation` 捐赠表(按**进程** target,donor 存
  有效优先级,自然支持近似链);`eff_prio` 有效优先级,`enqueue` 选队与
  `on_tick` 判抢占均用有效优先级(被抬升者不被中间优先级打断);ipc.rs
  NoPeer 阻塞前 `donate_on_block`、配对完成 `ipc_wake_with_msg` 撤销。
  内核线程 IPC 收消息经 `Thread.ipc_msg` + `take_ipc_msg`(帧路径仅用户)。
  回归:sched self_test 第 7 项 PIP + tests.rs IPC 压力(1000 次配对)。
- **2026-08-28 加固**:`map_user_page` 只接受分配器管理页;ecall 分发前校验 SPP=0;
  `on_tick` 最高优先级早退;`unmap_4k` 单地址 sfence.vma

## 链接脚本符号契约

`_kernel_start/_end`、`_stack_bottom/_top`、`_alloc_start` 等被 entry.S / panic.rs / mmu.rs 引用,改名必须同步修改引用处。

## 关键常量

- 内核链接基址:0x8020_0000(QEMU virt,OpenSBI 跳转地址)
- RAM:128MB @ 0x8000_0000(可由 FDT 覆盖)
- 栈:boot 64KB / trap 16KB,各自 4KB guard 页
- 线程栈:16KB(堆分配)