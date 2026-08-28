# 多核规划

## 现状(截至 M2 T3a)

- **多核引导完成(D7/D8/D9)**:4 核 QEMU 上 boot hart 用 **SBI HSM
  `hart_start`** 逐个启动副核 → 副核进 `secondary_main` 打印 `hart N
  online` → idle 停等;boot hart 等全部副核上线后打
  `M2 T3a: multi-core boot ok (N harts online)`。test-smp 断言
  1×`M0: boot ok` + 3×`hart N online` + T3a banner,10 连跑全确定。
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
- **副核无定时器/无调度器**(T3a 阶段):共享调度器 `on_tick` 会破坏
  boot hart 调度状态,副核绝不 enable_timer、不进共享调度器路径 ——
  T3b 加 per-CPU 调度后解除。

## 多核前置任务(D7/D8/D9 已完成,D19 待 T3b)

| # | 任务 | 状态 |
|---|---|---|
| D7 | per-hart 陷阱栈数组 | ✅ T3a 完成(陷阱/idle 栈数组 + sscratch 协议 + per-hart 定时器 deadline) |
| D8 | 副核唤醒与 bring-up | ✅ T3a 完成(SBI HSM `hart_start` 启动 + BOOT_SATP/BOOT_RELEASE 发布 + park 轮询) |
| D9 | 控制台输出锁 | ✅ T3a 完成(CONSOLE_LOCK + PANIC_OUTPUT + boot 期 locked_line) |
| D19 | 多核调度器支持 | ⏳ T3b(per-CPU 就绪队列/亲和性/全局 SCHED 锁保留) |

## 演进路径

1. ✅ **陷阱栈 per-hart**(D7):每个 hart 独立的陷阱栈 + `sscratch` 值
2. ✅ **定时器 per-hart**:`TIMER_DEADLINE`/`stimecmp` 均 per-hart
   (D7 一并落地)
3. ✅ **副核唤醒**(D8):SBI HSM `hart_start` 拉起副核 → per-hart init →
   idle 停等(**注意**:SBI IPI 实测不能唤醒 HSM 停驻副核,弃用;`send_ipi`
   保留待 T3b 跨核调度唤醒重新验证)
4. ⏳ **多核调度**(D19):per-CPU 就绪队列 + 亲和性,副核加定时器入调度

## 关键注意

- **`tp` 语义**:entry.S 已建立 `tp = hartid` 约定;副核 boot 期依赖 tp,
  用户线程会改 tp → per-hart 状态在陷阱内改从 sscratch 推导(D7)。
- **HSM 机制**:QEMU + OpenSBI 不会自动释放副核 —— 副核 warm boot 后
  停在其 HSM 状态机 `sbi_hsm_hart_wait`(等 START_PENDING=2),载荷必须
  显式 `hsm_hart_start`(与 Linux 多核引导协议一致)。
- **`ctx_valid`/`frame_valid` 不变量**:多核迁移可能出现单核从未见过的
  Blocked/Ready/idle 回退组合,T3b 需重新审计。
- **原子同步**:SpinLock/Mutex 已为 IRQ 安全,多核下 acquire/release 语义
  保持不变,但需验证内存序(T3b 实测)。

详见仓库 `docs/DEFERRED.md`、`docs/M2-DESIGN.md` 与
`docs/reports/2026-08-28-m2-t3a-multicore.md`。
