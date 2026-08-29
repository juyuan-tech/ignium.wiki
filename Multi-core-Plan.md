# 多核规划

## 现状(截至 M2 T3c)

- **共享内存 + 能力 revoke/dup(T3c)**:`mmap_share` 把一页物理内存映射进两
  进程地址空间(U 权限,cap = 共享页所有权);`cap_revoke` 对 `Cap::Shm` 撤
  双方 `SHM_VA` 映射 + 释放物理页 + 注册表出列,随后以"satp 切换全刷 + 本核
  `sfence.vma`"兜底(**跨核 TLB shootdown 简化**:M2 单页共享、revoke 即销毁页,
  无残留映射复用 —— 真实多核 shootdown 归 T4)。test-smp(-smp 4)断言 T3c 双
  banner(`M2 T3c: shared mem ok` / `M2 T3c: cap dup/revoke ok`)全绿,revoke
  后双 root `is_mapped(SHM_VA)==false` + 双槽失效 + 注册表出列。
- **per-CPU 调度完成(D19,T3b)**:调度器按 hart 分片 ——
  `ready: [[VecDeque;3]; MAX_HARTS]`、`current/idle/ticks_run` 数组化;
  `Thread.hart` = 亲和性(默认创建核)。**全局 SCHED 锁保留** → 无数据竞争,
  只改语义:线程恒在 `ready[threads[id].hart]`,只在亲和核上运行。副核
  `secondary_idle(hart)` 有就绪线程就 `do_switch`,否则 `wfi`(每核独立定时器)。
  测试 `smp_sched_test` 把线程分配到各在线核 + 确定性跨核 wake,banner
  `M2 T3b: per-CPU sched ok (N harts)` 单核/4 核均过。
- **跨核唤醒 = SBI IPI + SSIP(T3b 落地)**:`wake(id)` 入线程亲和核队列;
  目标核 idle 且非本核 → `send_ipi(1<<tgt)`(判定 + 发 IPI 同在 SCHED 锁临界区
  → 无丢失唤醒窗口)。S 模式软中断 scause=**1**,trap_handler 清 `sip.SSIP`
  返回原帧,idle 循环重查队列。**SBI IPI 实测可唤醒 S 模式 wfi 的副核**
  (与 T3a 的 HSM 停驻 M 模式不同 —— 见演进路径第 3 步)。IPI 失败仅降级为
  ≤1 tick 定时器唤醒,正确性不受影响。
- **多核引导完成(D7/D8/D9)**:4 核 QEMU 上 boot hart 用 **SBI HSM
  `hart_start`** 逐个启动副核 → 副核进 `secondary_main` 打印 `hart N
  online`;boot hart 等全部副核上线后打
  `M2 T3a: multi-core boot ok (N harts online)`。test-smp 断言
  1×`M0: boot ok` + 3×`hart N online` + T3a/T3b banner,全确定。
- **引导仲裁**:`BOOT_LOCK`(`.data` 段)原子竞争,boot hart 不一定是
  hart 0(QEMU -smp 4 实测在 0/1/2/3 间变化);副核唤醒循环遍历
  `0..expected` 跳过自身。
- **副核停车**:HSM 启动后副核进 `_start` → 输掉 BOOT_LOCK 仲裁 →
  `park` 纯轮询 `BOOT_RELEASE`(`.data` 初值 0)→ 载入 boot hart 发布的
  `BOOT_SATP` + `sfence.vma` 进同一 Sv39 身份映射 → per-hart idle/陷阱栈
  → `secondary_main`。
- **per-hart 陷阱栈(D7)**:陷阱栈/idle 栈为 per-hart 数组(stride 32K =
  16K 守护 + 16K 栈,MAX_HARTS 槽);`sscratch` 协议:陷阱外 = 本 hart
  槽顶,陷阱内 = 帧基址,`hartid = (sscratch − base) >> 15` 任意时刻可靠。
- **控制台锁(D9)**:`CONSOLE_LOCK` try_lock + 裸写回退(防 panic 死锁);
  boot 期整行原子用 `uart::locked_line`(阻塞,仅 SIE 全关窗口安全)。
- **副核已入调度(T3b)**:`secondary_main` = `enable_timer` + `irq_enable`
  + `secondary_idle(hart)`;副核 idle 不加入就绪队列,回退恒为 `idle[hart]`。
  真实线程退出/阻塞后 pick 回退 idle,按 idle 数据有效性二选一恢复回
  secondary_idle 循环:timer 抢占帧(frame_restore)/ 协作切换保存的 ctx
  (context_switch) —— 两条路径实测均正确。

## 多核前置任务(D7/D8/D9/D19 全部完成)

| # | 任务 | 状态 |
|---|---|---|
| D7 | per-hart 陷阱栈数组 | ✅ T3a 完成(陷阱/idle 栈数组 + sscratch 协议 + per-hart 定时器 deadline) |
| D8 | 副核唤醒与 bring-up | ✅ T3a 完成(SBI HSM `hart_start` 启动 + BOOT_SATP/BOOT_RELEASE 发布 + park 轮询) |
| D9 | 控制台输出锁 | ✅ T3a 完成(CONSOLE_LOCK + PANIC_OUTPUT + boot 期 locked_line) |
| D19 | 多核调度器支持 | ✅ T3b 完成(per-CPU 就绪队列/亲和性/全局 SCHED 锁保留 + 跨核 IPI 唤醒 + `set_affinity`) |

## 演进路径

1. ✅ **陷阱栈 per-hart**(D7):每个 hart 独立的陷阱栈 + `sscratch` 值
2. ✅ **定时器 per-hart**:`TIMER_DEADLINE`/`stimecmp` 均 per-hart
   (D7 一并落地)
3. ✅ **副核唤醒**(D8):SBI HSM `hart_start` 拉起副核 → per-hart init →
   idle 停等(**注意**:SBI IPI 不能唤醒 **HSM 停驻(M 模式)** 副核 —— boot
   弃用 IPI;但 IPI 可唤醒 **S 模式 wfi** 的副核,T3b 跨核调度已重新验证)
4. ✅ **多核调度**(D19,T3b):per-CPU 就绪队列 + 亲和性,副核加定时器入
   调度;跨核唤醒 = SBI IPI(SSIP,scause=1)走 trap_handler 软中断分支

## 关键注意

- **`tp` 语义**:entry.S 已建立 `tp = hartid` 约定;副核 boot 期依赖 tp,
  用户线程会改 tp → per-hart 状态在陷阱内改从 sscratch 推导(D7)。
- **HSM 机制**:QEMU + OpenSBI 不会自动释放副核 —— 副核 warm boot 后
  停在其 HSM 状态机 `sbi_hsm_hart_wait`(等 START_PENDING=2),载荷必须
  显式 `hsm_hart_start`(与 Linux 多核引导协议一致)。
- **`ctx_valid`/`frame_valid` 不变量**:T3b 已审计并实测 —— 副核 idle 的
  两条恢复路径(timer 抢占 frame_restore / 协作切换 context_switch)均正确
  回 `secondary_idle` 循环;Blocked/Ready/idle 回退组合经 smp_sched_test
  覆盖。
- **原子同步**:SpinLock/Mutex 为 IRQ 安全,多核下 acquire/release 语义不变;
  T3b 在 SCHED 锁临界区内完成"判定目标核 idle + 发 IPI" → 与目标核
  "查空 → wfi"互斥,无丢失唤醒窗口(已实测)。

详见仓库 `docs/DEFERRED.md`、`docs/M2-DESIGN.md` 与
`docs/reports/2026-08-28-m2-t3a-multicore.md`、
`docs/reports/2026-08-28-m2-t3b-percpu-sched.md`、
`docs/reports/2026-08-29-m2-t3c-sharedmem-cap.md`。
