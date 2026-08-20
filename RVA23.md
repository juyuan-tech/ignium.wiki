# RVA23 兼容性

## 现状(RVA23 P1 已落地)

| 项 | 当前 |
|---|---|
| 编译目标 | `riscv64gc-unknown-none-elf` = RV64IMAFDC + Zicsr/Zifencei |
| RVA23 P1 扩展编译 | ✅ `make test-rva23`:`-C target-feature=+zba,+zbb,+zbs,+zicond`,`-cpu max` 冒烟 |
| ISA 探测 | ✅ `cpu.rs` 从 FDT `riscv,isa` 属性解析(QEMU virt 实测输出 `rv64imafdch_zicbom_zicboz_...`) |
| CI 双基线 | ✅ 默认 CPU + `-cpu max` 双跑(RVA23 job) |

## 分阶段支持计划

### P1(已实现,M1.5)
- [x] `-C target-feature` 启用 Zba+Zbb+Zbs(+Zicond)
- [x] CI `-cpu max` 引导矩阵(与默认 CPU 双跑)
- [x] `cpu.rs` 启动探测:读 FDT `riscv,isa`,记录扩展

### P2(M2)
- [ ] **Zicboz** 实现 `mem::zero_page`(无 Zicboz 时回退循环)
- [ ] **Svpbmt** 为 MMIO/页表页设置内存类型(真机正确性)
- [ ] **Zacas** 引入双字原子(能力表/无锁队列)
- [x] ~~Sstc~~ 定时器 stimecmp —— **已实现(D17)**

### P3(M2+,可选)
- [ ] Svinval TLB 失效接口
- [ ] Zicbom DMA 一致性
- [ ] V 向量:与 FPU 上下文保存一并设计

## 约束与决策

- **内核不依赖 V/H**:向量/虚拟化留给用户态/虚拟机层
- **SBI 定时器 vs Sstc**:**D17 已实现** —— 首次定时器一律 SBI(通用,无非法指令风险),
  经 FDT `riscv,isa` 检测含 `sstc` 才切回 stimecmp 直写(性能);无 SSTC 平台自动用
  SBI 回退并告警(见 DEFERRED D17)。
- **双 CPU 基线**:保证"带扩展编译,子集平台仍可运行"(扩展指令仅在使用处出现,且有运行时回退)
- RVA23 合规的外部证据:CI 在 `-cpu max` 下跑全部测试 + 内核启动输出 ISA 能力表

详见仓库 `docs/RVA23.md` 与 DEFERRED.md D16/D17。