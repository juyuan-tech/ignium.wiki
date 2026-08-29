# 路线图

串行推进,每步验收通过才进下一步。预估每周 8~10 小时,总跨度约 12 个月。

## 兼容层级

- **L1 syscall ABI 级**:系统调用号/ABI 对齐 OpenHarmony 轻量系统 —— 阶段 2 完成
- **L2 libc 级**:移植 musl,OpenHarmony 组件 C 代码可直接编译运行 —— 阶段 3 完成
- **L3 组件级**:跑通 lwIP 与 OpenHarmony 轻量系统样例应用 —— v0.2 里程碑

## 已完成

| 里程碑 | 内容 | 状态 |
|---|---|---|
| M0 | QEMU 启动 + UART 打印 | ✅ |
| M1 | trap/定时器/物理内存 buddy/Sv39 分页/内核堆/调度器/同步原语 | ✅ |
| M1.5 | FDT 解析 + 板级参数运行时化 / 页权限拆分 / 栈守护页 / RVA23 P1 / 压力自检 / 页表接口补全 / D17 SSTC+SBI 定时器双路径 | ✅ |

## M2(进行中:T0 ✓ / T1 ✓ / T1.5 ✓ / T2a ✓ / T2b ✓ / T3a ✓ / T3b ✓ / T3c ✓ → 下一步 M3)

- 设计:`docs/M2-DESIGN.md`(U/S 切换、L1 ABI、IPC、能力、每进程地址空间),实现顺序 T0→T3
- **T0 ✓**:D10 用户页清零、`mmu::map_user_page`(U 位/拒绝覆盖/参数 + 物理页范围校验)、
  线程 TCB/ID 槽复用
- **T1 ✓**:用户线程 U 模式执行 + ecall 系统调用往返(`sys_get_ticks`/`sys_exit`)、
  `spawn_user` / `exit_from_trap`(正确帧切换)
- **T1.5 ✓**:每进程独立地址空间(独立 satp 根表 + 切换,双进程同 VA 隔离)+
  用户栈守护页(D20)
- **T2a ✓**:同步 IPC 核心 —— `ipc_send(3)`/`ipc_recv(4)` 寄存器消息(5 字)+
  阻塞配对 + 简化能力表(未授权 → `-EACCES`)+ **D22 woken 抢占**(被唤醒
  线程可抢占忙循环)。详见 `docs/reports/2026-08-28-m2-t2a-ipc.md`。
- **T2b ✓**:优先级继承(PIP,按进程捐赠表 + 有效优先级)+ IPC 压力测试
  (内核线程 send/recv 环 1000 次)。详见 `docs/reports/2026-08-28-m2-t2b-pip.md`。
- **T3a ✓**:多核 bring-up —— 多核前置 D7(per-hart 陷阱栈)+ D8(SBI HSM
  副核唤醒)+ D9(控制台锁)。4 核 QEMU 全部上线 idle,banner
  `M2 T3a: multi-core boot ok (4 harts online)`。详见
  `docs/reports/2026-08-28-m2-t3a-multicore.md`。
- **T3b ✓**:D19 **per-CPU 调度器**(per-CPU 就绪队列 + 亲和性 + 全局 SCHED
  锁保留 + 跨核 SBI IPI 唤醒 + `set_affinity`)。`smp_sched_test` 把线程
  分配到各在线核 + 确定性覆盖 IPI 链路,banner
  `M2 T3b: per-CPU sched ok (4 harts)`。详见
  `docs/reports/2026-08-28-m2-t3b-percpu-sched.md`。
- **T3c ✓**:**共享内存 + 能力 revoke/dup** —— `mmap_share`(syscall 5)把一页
  物理内存映射进两进程地址空间(`SHM_VA=0x5000_0000`,cap = 共享页所有权,双槽
  改授 `Cap::Shm`);Cap 枚举化 + `cap_duplicate`(syscall 7)+ `cap_revoke`
  (syscall 6:Shm 整页撤销含 tlb_flush / Proc 清槽);syscall 路径 pid/slot
  全非 panic 校验。banner `M2 T3c: shared mem ok` / `M2 T3c: cap dup/revoke ok`。
  详见 `docs/reports/2026-08-29-m2-t3c-sharedmem-cap.md`。**M2 收官**。

## 后续

- **M3**:用户态服务 + shell(uart/fs/net/spawn 服务化,musl+busybox)
- **M4**:健壮性 + L3 兼容(lwIP + OpenHarmony 样例)
- **M5**:x86_64 移植

## 发布策略

- GitHub + Gitee 双平台
- 每里程碑 tag(`v0.1.0-M1.5` 等)+ Release
- v0.1:阶段 3 完成(约 8 个月),主线 = 微内核 + L2

## 真机规划

真机 bring-up(选板如 Milk-V Duo / VisionFive 2)推迟到 M2 之后,届时架构定型有用户态可演示。