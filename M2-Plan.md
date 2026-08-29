# M2 规划:用户进程 / IPC / 能力 / 多核前置

> 完整设计见仓库 `docs/M2-DESIGN.md`。M2 为分水岭里程碑(U/S 特权级 + 用户进程 + IPC)。

## 目标

- U/S 特权级 + **每进程独立地址空间**(独立 Sv39 根表)
- 系统调用机制 + **L1 ABI 定义**(对齐 LiteOS-A 风格)
- 进程管理:spawn / exit / wait
- ELF 加载器(RISC-V)
- **IPC**:同步 + 寄存器消息 + 阻塞/唤醒 + 优先级继承
- 能力模型简化版(未授权 IPC 被拒)
- 多核前置:D7/D8/D9 ✅ 已完成(T3a)/ D19 ✅ 已完成(T3b);T3 收官
  (共享内存 + 能力 revoke/dup)✅ 已完成(T3c)

## 前期准备(T0 地基,已启动)

| 项 | 状态 |
|---|---|
| `docs/M2-DESIGN.md` 设计文档 | ✅ 已入库 |
| D10 用户页清零 `mem::alloc_pages_zeroed` | ✅ 已实现(+整块清零) |
| 用户映射契约 `mmu::map_user_page` | ✅ 已实现(vaddr 范围/paddr 对齐/拒绝覆盖/U 位) |
| 线程 TCB/ID 槽复用(防 MAX_THREADS 硬顶) | ✅ 已实现(T0 完成) |
| D22 woken 高优抢占(IPC 前置) | ✅ 已实现(T2a) |

## 实现顺序(里程碑内)

- **T0**:✅ 地基(TCB 复用、用户页、页表契约)已完成
- **T1**:✅ U/S 切换 + ecall 入口 + syscall 分发 + spawn/exit 已完成
  (用户线程 U 模式执行、`sys_get_ticks`/`sys_exit`)
- **T1.5**:✅ 每进程独立地址空间(独立 satp 根表 + 切换)+ 用户栈守护页(D20)已完成
- **T2a**:✅ 同步 IPC 核心(寄存器消息 5 字 + 阻塞配对 + 简化能力表 + D22
  woken 抢占)已完成
- **T2b**:✅ 优先级继承(PIP)+ IPC 压力测试已完成
- **T3a**:✅ 多核 bring-up(多核前置 D7 per-hart 陷阱栈 + D8 副核唤醒 + D9
  控制台锁)已完成 —— SBI HSM `hart_start` 启动副核,test-smp 断言
  1×`M0: boot ok` + 3×`hart N online` + T3a banner 全绿。
  详见仓库 `docs/reports/2026-08-28-m2-t3a-multicore.md`
- **T3b**:✅ D19 **per-CPU 调度器**已完成 —— per-CPU 就绪队列/亲和性/全局
  SCHED 锁保留 + `set_affinity` + 副核 `secondary_idle` + 跨核唤醒(SBI IPI
  + SSIP)。`smp_sched_test` 把线程分配到各在线核 + 确定性覆盖 IPI 链路,
  banner `M2 T3b: per-CPU sched ok (N harts)`。详见仓库
  `docs/reports/2026-08-28-m2-t3b-percpu-sched.md`
- **T3c**:✅ **共享内存 + 能力 revoke/dup**已完成 —— 新模块 `shm.rs`:
  `mmap_share`(syscall 5)把一页物理内存映射进两个进程地址空间
  (`SHM_VA=0x5000_0000`,cap = 共享页所有权,双槽改授 `Cap::Shm`);能力槽
  Cap 枚举化(`Cap::Proc`/`Cap::Shm`)+ `cap_duplicate`(syscall 7)+
  `cap_revoke`(syscall 6:Shm → 整页撤销含 tlb_flush,Proc → 清槽);syscall
  路径 pid/slot 全非 panic 校验。详见仓库
  `docs/reports/2026-08-29-m2-t3c-sharedmem-cap.md`

## 关键设计点

- **过渡**:ecall → S trap → 分发 → sret 回用户(SPP=U);跨进程切换换 satp + `sfence.vma`(T1.5 已实现)
- **内核共享**:每进程页表均映射内核高半区(U=0);用户区 U=1 页级隔离(T1.5 已实现)
- **IPC**:发送/接收方阻塞等待配对后交换唤醒(基于现有 block/wake)。
  T2a 已落地:`ipc_send(3)`/`ipc_recv(4)` 寄存器消息(a1-a5 5 字)+
  `PendingSend`/`PendingRecv` FIFO 配对 + 能力授权(未授权 → `-errno`)
- **优先级继承(PIP,T2b 已落地)**:IPC 等待方把其有效优先级**按进程**捐赠给
  期望对方进程(调度器 Donation 表 + `eff_prio`,`enqueue` 选队 /
  `on_tick` 判抢占都用有效优先级);NoPeer 阻塞前登记、配对完成撤销。
  被捐赠线程可抢占中间优先级忙循环、完成配对、唤醒等待方(防反转)。
  D22 提供抢占基础

## 里程碑纪律

- M2 为分水岭,**务必在此停下验收**(ROADMAP)
- 多核前置(D7/D8/D9/D19)必须先于 IPC 压力测试,避免每核独立调度的先天语义缺陷