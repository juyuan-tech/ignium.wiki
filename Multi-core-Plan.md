# 多核规划

## 现状(截至 M1.5)

- **单核**:仅 boot hart 运行,副 hart 在 `entry.S` 的 `park` 循环中 `wfi` 等待
- **引导仲裁**:`BOOT_LOCK`(`.data` 段)原子竞争,boot hart 不一定是 hart 0(QEMU -smp 4 实测为 hart 3)
- **副核停车**:赢家清零 BSS + 引导,其余 `park` 不触碰共享内存
- **全局单陷阱栈**:`sscratch` 存 `_trap_stack_top`,仅单核可用

## 多核前置任务(DEFERRED D7/D8/D9/D19)

| # | 任务 | 说明 |
|---|---|---|
| D7 | per-hart 陷阱栈数组 | 陷阱栈从全局单栈改为按 `hartid/tp` 索引的数组,`sscratch` 指向 per-hart 栈顶 |
| D8 | 副核唤醒与 bring-up | 引导者初始化完成后通过 SBI IPI 或 HSM 扩展唤醒副核;副核初始化 per-hart 陷阱栈后加入调度 |
| D9 | 控制台输出锁 | `uart::putc` 加 IRQ 安全锁,防多核输出交错 |
| D19 | 多核调度器支持 | per-CPU 空闲线程/就绪队列(或全局锁+迁移)/线程亲和性;当前 SCHED 全局锁在单核下正确,多核下可用但不缩放 |

## 演进路径

1. **陷阱栈 per-hart**(D7):每个 hart 独立的陷阱栈 + `sscratch` 值
2. **定时器 per-hart**:`TIMER_DEADLINE` 与 `stimecmp` 均 per-hart,防止 hart 互相改写计时器(DEFERRED)
3. **副核唤醒**(D8):SBI HSM/IPI 拉起副核 → per-hart init → 进入调度
4. **多核调度**(D19):per-CPU 就绪队列 + 负载均衡/线程亲和性

## 关键注意

- **`tp` 语义**:entry.S 已建立 `tp = hartid` 约定,副核将继承 per-hart 状态
- **`ctx_valid`/`frame_valid` 不变量**:多核迁移可能出现单核从未见过的 Blocked/Ready/idle 回退组合,需重新审计
- **原子同步**:SpinLock/Mutex 已为 IRQ 安全,多核下 acquire/release 语义保持不变,但需验证内存序

详见仓库 `docs/DEFERRED.md` 与 `docs/DESIGN.md`。