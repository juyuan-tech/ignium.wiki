# Ignium 炬元微内核

> 从零开发、开源的 **Rust 微内核**,面向 **RISC-V 优先**、兼容 **OpenHarmony 生态**。
> 由商丘炬元科技有限公司开发,Apache-2.0 许可。

## 项目定位

- **纯微内核**:内核只含 IPC / 调度 / 内存 / 能力,不掺兼容代码
- **兼容策略**:OpenHarmony / POSIX 兼容全部在用户态(syscall 翻译层 + musl + 服务进程)
- **目标接口**:LiteOS-A 风格 POSIX 子集(接口对齐、代码自研)
- **架构规划**:RISC-V 优先,x86_64 后期移植
- **安全**:`unsafe` 限制在最小硬件层,外部 AI 独立审计每轮

## 快速开始(WSL2)

```bash
sudo apt install -y qemu-system-misc
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

make test       # 编译 + QEMU 冒烟(CI 同款)
make qemu       # 交互运行
make gdb        # QEMU + GDB 调试(端口 1234)
make test-smp   # 多核引导仲裁冒烟
make test-rva23 # RVA23 P1:Zba/Zbb/Zbs+Zicond 扩展 + -cpu max
```

> **不想装工具链?** 仓库 `.devcontainer/` 提供 Docker 隔离环境,宿主机零污染:
> 构建镜像后 `.devcontainer/docker-make.sh test` 即可(详见仓库 README)。

**质量门禁**:`make clippy`(零警告)/ `make fmt` / `make test` 全绿才能提交。

## 里程碑状态

| 里程碑 | 状态 |
|---|---|
| M0 | ✅ QEMU 启动 + UART 打印 |
| M1 | ✅ trap/定时器/内存管理/分页/内核堆/调度/同步原语 |
| M1.5 | ✅ FDT 解析/页权限拆分/栈守护页/RVA23 P1/压力自检/页表接口补全/D17 SSTC+SBI 定时器/D2-D6 |
| **M2** | 🔄 进行中:**T0 ✓ / T1 ✓ / T1.5 ✓ / T2a ✓ / T2b ✓ / T3a ✓ / T3b ✓ / T3c ✓**(同步 IPC 核心 + 简化能力表 + D22 woken 抢占 + **优先级继承 PIP** + **IPC 压力测试** + **多核 bring-up D7/D8/D9** + **per-CPU 调度器 D19** + **共享内存 + 能力 revoke/dup**)→ **T3 收官(待 M2 验收)→ 下一步 M3** |
| M3 | 用户态服务 + shell |
| M4 | 健壮性/测试 + OpenHarmony 组件移植 |
| M5 | x86_64 移植 |

## 近期更新

- **2026-08-29**:M2 T3c **共享内存 + 能力 revoke/dup**(T3 收官)—— 新模块
  `shm.rs`:`mmap_share`(syscall 5)把一页物理内存映射进两个进程地址空间
  (`SHM_VA=0x5000_0000`,cap = 共享页所有权,双槽改授 `Cap::Shm`,失败完整
  回滚);能力槽 Cap 枚举化 + `cap_duplicate`(syscall 7)+ `cap_revoke`
  (syscall 6:Shm → 撤双方映射 + 释放页 + 注册表出列 + tlb_flush,Proc → 清
  槽);syscall 路径 pid/slot 全非 panic 校验(`pid_root`)。实测修复
  `boot_shm_test` B 端 S 型 STORE 编码 bug(`sw t3` rs2 错写 → 正确
  `0x01c2a023`)。详见仓库 `docs/reports/2026-08-29-m2-t3c-sharedmem-cap.md`。
- **2026-08-28**:M2 T3b **per-CPU 调度器(D19)** —— 就绪队列/current/idle/
  时间片按 hart 分片 + 线程亲和性(`set_affinity`,全局 SCHED 锁保留)+ 副核
  `secondary_idle` + **跨核唤醒 = SBI IPI + SSIP**(scause=1 软中断分支;判定
  与发 IPI 同在锁临界区,无丢失唤醒窗口)。`smp_sched_test` 把线程分配到各
  在线核 + 确定性覆盖 IPI 链路,test-smp 断言 T3a/T3b banner 全绿。实测
  修复 `CAUSE_SUPERVISOR_SOFTWARE` 常量错误(误写 3,应为 1)。详见仓库
  `docs/reports/2026-08-28-m2-t3b-percpu-sched.md`。
- **2026-08-28**:M2 T3a **多核 bring-up** —— 多核前置 D7(per-hart 陷阱栈/
  sscratch 协议)+ **D8(SBI HSM `hart_start` 副核唤醒**;QEMU+OpenSBI 不会
  自动释放副核,须显式 HSM 启动)+ D9(控制台锁 + boot 期 `locked_line`
  整行原子)。4 核 QEMU 全部上线 idle,test-smp 断言 3×`hart N online` +
  banner `M2 T3a: multi-core boot ok (4 harts online)` 全绿。详见仓库
  `docs/reports/2026-08-28-m2-t3a-multicore.md`。
- **2026-08-28**:M2 T2b **优先级继承(PIP)**(按进程捐赠表 + 有效优先级,
  `enqueue` 选队 / `on_tick` 判抢占都用有效优先级;NoPeer 阻塞前登记、
  配对完成撤销)+ **IPC 压力测试**(内核线程 send/recv 环 1000 次,无丢失
  无损坏)+ 内核线程 IPC 消息路径(`take_ipc_msg`)。详见仓库
  `docs/reports/2026-08-28-m2-t2b-pip.md`。
- **2026-08-28**:M2 T2a **同步 IPC**(`ipc_send`/`ipc_recv` 寄存器消息 5 字 +
  阻塞配对)+ **简化能力表**(未授权 cap → `-EACCES` 拒绝)+ **D22 woken
  抢占**(被唤醒线程可抢占忙循环,优先级继承前置)。详见仓库
  `docs/reports/2026-08-28-m2-t2a-ipc.md`。
- **2026-08-28**:M2 T1.5 **每进程独立地址空间**(独立 satp 根表 + 切换,
  双进程同 VA 隔离实测)+ **用户栈守护页(D20)**。详见仓库
  `docs/reports/2026-08-28-m2-t15-addrspace.md`。
- **2026-08-28**:安全加固(`map_user_page` 物理页范围校验 / ecall SPP 校验)+
  性能优化(on_tick 早退 / 单地址 sfence);文档结构规整与路线图补全。
  详见仓库 `docs/reports/2026-08-28-*.md`。

## 导航

- [架构设计](Architecture)
- [内核模块](Kernel-Modules)
- [构建与测试](Build-and-Test)
- [路线图](Roadmap)
- [**M2 规划(用户进程/IPC/能力)**](M2-Plan)
- [RVA23 适配](RVA23)
- [多核规划](Multi-core-Plan)
- [外部 AI 审计](External-Audits)