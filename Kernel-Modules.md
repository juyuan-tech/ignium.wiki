# 内核模块

`kernel/src/` 下的模块一览(架构隔离层在 `kernel/src/arch/`)。

| 模块 | 职责 |
|---|---|
| `main.rs` | 入口 + 启动顺序(依赖关系见注释)+ T3a 多核:BOOT_SATP/BOOT_RELEASE 发布 + `wake_secondaries`(SBI HSM 启动副核 + 有界等待)+ T3b `secondary_main`(`enable_timer` + `irq_enable` + `sched::secondary_idle`)+ T3c `shm::init`(boot_tests 前容量预留) |
| `board.rs` | 板级平台参数(FDT 运行时推导,回退 QEMU 默认值)+ T3a `cpu_count`/`kernel_start_addr` |
| `cpu.rs` | CPU 能力检测与 ISA 诊断(RVA23 P1 + D17:驱动 SSTC/SBI 定时器选择) |
| `fdt.rs` | FDT 最小解析器(RAM/UART/定时器频率/保留区/ISA 字符串/cpu 数) |
| `entry.S` | `_start`:SIE 清零/gp 初始化/BOOT_LOCK 仲裁/清 BSS/设栈/早期 trap stub;T3a 副核引导:park(轮询 BOOT_RELEASE)+ boot_done(载入 BOOT_SATP + per-hart 栈/陷阱栈 → secondary_main) |
| `logger.rs` | 分级日志(error/warn/info/debug/trace + tick) |
| `panic.rs` | panic:位置/消息/CPU dump/栈水位/双 panic 保护 |
| `process.rs` | 进程与每进程独立地址空间(M2 T1.5:id → satp 根表)+ 能力表(T2a grant_cap/cap_target,MAX_CAPS=8;T3c **Cap 枚举化** `Cap::Proc/Shm` + grant_shm_cap + cap_duplicate + cap_revoke + pid_root 非 panic 读取) |
| `shm.rs` | 共享内存(M2 T3c:`mmap_share` syscall 5 一页物理内存映射进两进程地址空间 `SHM_VA=0x5000_0000`,cap = 共享页所有权,双槽改授 `Cap::Shm`,失败完整回滚;`shm_revoke` 撤双方映射 + 释放页 + 注册表槽式出列 + tlb_flush) |
| `ipc.rs` | 同步 IPC(M2 T2a/T2b:寄存器消息 5 字 + 阻塞配对 PendingSend/PendingRecv + 能力授权,未授权 → -errno;NoPeer 阻塞前登记 PIP 捐赠;T3c 目标解析匹配 `Cap::Proc`,`Cap::Shm` → `-EINVAL`) |
| `uart.rs` | NS16550 驱动(DLAB 陷阱 + MMIO fence + 有界发送)+ T3a D9 `CONSOLE_LOCK`(try_lock + 裸写回退 + `PANIC_OUTPUT`)+ boot 期 `locked_line`(阻塞整行原子) |
| `sbi.rs` | SBI 调用封装(ecall:TIME 扩展定时器回退 + HSM `hart_start` 副核启动 + T3b `send_ipi`(SBI_EXT_IPI,跨核调度唤醒已落地)) |
| `mem.rs` | buddy 物理内存分配器(order 0-12 + FDT 保留区刻蚀) |
| `mmu.rs` | Sv39 页表 + 内核身份映射(段级权限拆分)+ M2 用户映射(map_user_page,物理页范围校验)+ 每进程根表(create_user_root/switch_root/is_mapped)+ T3a per-hart 陷阱/idle 栈守护 unmap + T3c `tlb_flush`(共享页 revoke 全量冲刷) |
| `heap.rs` | 内核堆(slab 16B..2KB + buddy 页路径,#[global_allocator]) |
| `sched.rs` | 线程调度器(协作+抢占/时间片/优先级/idle/退出,含 spawn_user 用户线程 + 每进程 satp 切换 + IPC 阻塞/唤醒 + D22 woken 抢占 + T2b PIP 捐赠表/有效优先级)+ T3b **per-CPU**(`ready`/`current`/`idle`/`ticks_run` 按 hart,`Thread.hart` 亲和性 + `set_affinity` + `secondary_idle` + 跨核 `wake` 发 IPI) |
| `syscall.rs` | 用户态系统调用分发(M2 T1/T2a:a7 传号、a0 返回,GET_TICKS/EXIT/IPC_SEND/IPC_RECV;T3c 增 SHM_MAP=5/CAP_REVOKE=6/CAP_DUP=7 + `SYS_ERR_*` errno 单一来源) |
| `sync.rs` | 同步原语(IRQ 安全 SpinLock/阻塞式 Mutex/Condvar + T3a D9 `try_lock`) |
| `arch/riscv64.rs` | 架构实现(陷阱处理/定时器 SSTC+SBI 双路径/context_switch/frame_restore)+ T3a per-hart 陷阱栈(`init_traps(hartid)`/`read_sscratch`/`hartid()`/per-hart TIMER_DEADLINE)+ T3b SSIP 使能(sie.SSIP)+ 软中断分支(scause=1 清 `sip.SSIP` 返回帧) |
| `arch/riscv64.S` | 陷阱向量/context_switch/frame_restore/cpu_state 汇编 + T3a per-hart sscratch 协议(帧基址/嵌套检测) |
| `arch/riscv64.rs` 定时器 | D17:`arm_timer` 按能力选 stimecmp 或 SBI;`USE_SSTC` 标志;enable_timer 首次 SBI;T3a per-hart deadline |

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
- **M2 T3a 多核 bring-up**:
  - **D7 per-hart 陷阱栈**:陷阱/idle 栈 per-hart 数组(stride 32K = 16K 守护
    + 16K 栈,MAX_HARTS 槽);`sscratch` 协议改版 —— 陷阱外 sscratch = 本
    hart 槽顶,陷阱内 = 帧基址(每级嵌套更新);`hartid = (sscratch − base)
    >> 15` 任意时刻可靠(不依赖 tp,用户线程会改 tp)。
  - **D8 副核唤醒**:QEMU+OpenSBI **不会自动释放副核** —— 副核 warm boot
    后停在其 HSM 状态机 `sbi_hsm_hart_wait`(等 START_PENDING=2)。boot hart
    发布 `BOOT_SATP`/`BOOT_RELEASE`(.data)→ 对每个非自身副核
    `sbi_hsm_hart_start(h, _start, S, h)`(与 Linux 多核引导协议一致);
    副核进 `_start` → 输 BOOT_LOCK → park 轮询 BOOT_RELEASE → 载 satp 进
    同一 Sv39 身份映射 → per-hart 栈/陷阱栈 → `secondary_main` → idle。
    **SBI IPI 不能唤醒 HSM 停驻(M 模式)副核** —— boot 弃用 IPI;但 T3b
    已重新验证 **IPI 可唤醒 S 模式 wfi 的副核**(跨核调度唤醒)。
  - **D9 控制台锁**:`CONSOLE_LOCK`(try_lock + 裸写回退 + `PANIC_OUTPUT`
    防 panic 死锁);boot 期整行原子用 `uart::locked_line`(阻塞,仅 SIE 全关
    窗口安全;曾试"有界重试"实测更糟 —— 慢串口下竞争者重试耗尽全回退)。
  - **test-smp 断言**:1×`M0: boot ok`(boot hart 不一定是 hart 0)+ 3×
    `hart N online` + `M2 T3a: multi-core boot ok (4 harts online)` + 无 panic。
- **M2 T3b per-CPU 调度器(D19)**:
  - **数据结构 per-CPU 化**:`ready: [[VecDeque;3]; MAX_HARTS]`、
    `current/idle/ticks_run` 数组化;`Thread.hart` = 亲和性(默认创建核)。
    **全局 SCHED 锁保留** → 无数据竞争,只改语义:线程恒在
    `ready[threads[id].hart]`,只在亲和核上运行。7 处 ready 触点按线程的
    hart 索引(非运行核)。
  - **`secondary_idle(hart)`**:idle 不入就绪队列;`pick_next(hart)` 有就绪
    → `do_switch`,否则 `wfi`。线程退出/阻塞后回退 `idle[hart]`,按 idle
    数据有效性二选一恢复回循环:timer 抢占帧(frame_restore)/ 协作切换
    ctx(context_switch)—— 两条路径实测正确。
  - **跨核唤醒 = SBI IPI + SSIP**:`wake(id)` 入亲和核队列;目标核 idle 且
    非本核 → `send_ipi(1<<tgt)`(判定 + 发 IPI 同在 SCHED 锁临界区 → 无
    丢失唤醒窗口)。`enable_timer` 使能 `sie.SSIP`;trap_handler 增
    `CAUSE_SUPERVISOR_SOFTWARE = 1` 分支(实测修复:误写 3 是 **M** 模式
    软中断,会导致 IPI 落入 unhandled → halt 副核),清 `sip.SSIP` 返回
    原帧,idle 循环重查队列。IPI 失败仅降级 ≤1 tick 定时器唤醒。
  - **`set_affinity(id, hart)`**:Ready 跨核迁移 / Blocked 改 hart / 其余
    fail-loudly;供"把线程分配到各核"验收。
  - **`tests::smp_sched_test`**:阶段 1 对每个在线核 spawn + `set_affinity`,
    线程写每核 atomic 槽,断言槽 == 亲和核、计数 == 在线核数;阶段 2 用
    `sched::is_blocked` 等线程真正 Blocked 后跨核 `wake`(确定性覆盖 IPI
    链路,绕过 woken-flag 竞态)。banner
    `M2 T3b: per-CPU sched ok (N harts)` 单核/4 核均过。
- **M2 T3c 共享内存 + 能力 revoke/dup**:
  - **Cap 枚举化**:能力槽 `[Option<Cap>; MAX_CAPS]`,`enum Cap { Proc(usize),
    Shm(usize) }`;`grant_cap`(Proc)签名不变,新增 `grant_shm_cap`;`cap_target`
    → `Result<Cap, CapError>`;`cap_errno` 统一编码(InvalidSlot/WrongType→
    EINVAL、NotFound→EACCES、ShmNotFound→ENOENT)。IPC 目标解析只接受
    `Cap::Proc`,`Cap::Shm` → `-EINVAL`。
  - **`mmap_share`(syscall 5)**:调用方 `a_slot` 须持 `Cap::Proc(peer)`(定
    对端 + 授权);`len==4096`(单页,其余 `-EINVAL`);`alloc_pages_zeroed(0)`
    → 在固定 `SHM_VA=0x5000_0000`(与 0x4000_0000 用户测试段不重叠)分别
    `map_user_page` 进双 root(U|R|W,任一失败回滚 unmap+free)→ 注册表入列
    (槽式 id 稳定 + free 池复用,表满回滚 `-ENOMEM`)→ **双槽改授
    `Cap::Shm(id)`**(覆盖原 Proc cap = 能力即所有权,旧 IPC 许可消失)。
    失败路径全回滚,不泄漏页、不留半映射。
  - **`cap_revoke`(syscall 6)**:槽内 `Cap::Shm` → `shm_revoke(id)`(撤双方
    `SHM_VA` 映射 + 清双方槽 + `free_pages` + 注册表出列 + `tlb_flush`;
    跨核 shootdown 以 satp 切换全刷简化,真实 shootdown 归 T4);`Cap::Proc`
    → `clear_cap`(仅清本槽,幂等)。`cap_duplicate`(syscall 7)复制槽值(共享
    所有权不变)。
  - **非 panic syscall 路径**:新增 `pid_root(pid) -> Option<usize>`;
    `mmap_share` 对端 pid / 双槽 / len 全前置校验,用户非法 pid/slot 不触发
    `root()` panic(fail-loudly 只留给内核自身编程错误)。
  - **errno 单一来源**:`SYS_ERR_EINVAL/EACCES/ENOENT/ENOMEM` 统一放
    syscall.rs,ipc.rs 别名与 `process::cap_errno` 全部引用。
  - **回归**:`boot_shm_test`(建 → A 写 0xA5 → B 读回 + 写 0xB5 → B 用户态
    revoke → 断言双映射消失/双槽 NotFound/注册表出列)、`boot_cap_test`
    (Proc cap dup + revoke,dup 副本不受影响)。**实测修复** B 端 S 型 STORE
    编码 bug:`sw t3, 0(t0)` 误编为 `0x00c2a023`(rs2=a2),正确 `0x01c2a023`
    (rs2=t3)。

## 链接脚本符号契约

`_kernel_start/_end`、`_stack_bottom/_top`、`_alloc_start` 等被 entry.S / panic.rs / mmu.rs 引用,改名必须同步修改引用处。

## 关键常量

- 内核链接基址:0x8020_0000(QEMU virt,OpenSBI 跳转地址)
- RAM:128MB @ 0x8000_0000(可由 FDT 覆盖)
- 栈:boot 64KB / per-hart 陷阱+idle 栈数组(stride 32K = 16K 守护 + 16K 栈,
  MAX_HARTS=4 槽;均先于 `_alloc_start`,红线 4 之后无 SHF_ALLOC 段)
- 线程栈:16KB(堆分配)