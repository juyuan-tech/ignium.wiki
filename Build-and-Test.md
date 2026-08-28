# 构建与测试

## 环境

- **开发在 WSL2 (Ubuntu 24.04)**:编译、QEMU 测试、审计
- **容器替代(宿主机零污染)**:仓库 `.devcontainer/`(Docker:ubuntu:24.04 + Rust 1.97.1 +
  QEMU,rsproxy 镜像源)—— 构建镜像后 `.devcontainer/docker-make.sh test|clippy|fmt`
- Windows 侧仅文件编辑与 git,不要尝试在 Windows 直接构建
- 工具链锁定 **Rust 1.97.1**(rust-toolchain.toml 与 CI 双端同步)

## 构建

```bash
cargo build            # dev profile(overflow-checks + debuginfo)
cargo build --release  # release profile(同样开启 overflow-checks)
```

## 质量门禁(每次改动后必跑)

```bash
make clippy        # cargo clippy --release -- -D warnings(零警告)
make fmt           # cargo fmt --check
make test          # QEMU 启动冒烟(默认 CPU)
make test-smp      # 多核引导仲裁冒烟(-smp 4)
make test-rva23    # RVA23 P1:Zba/Zbb/Zbs+Zicond + -cpu max
```

> `test-rva23` 产物在独立 `target-rva23/`(不污染标准 `target/`,
> 默认 CPU 直跑标准 ELF 始终有效);`make clean` 一并清理。

三条(或五条)全绿才能提交。

## QEMU 参数

```bash
qemu-system-riscv64 -M virt -m 128M -nographic -bios default \
  -kernel target/riscv64gc-unknown-none-elf/release/ignium-kernel
```

- `-bios default`:使用 QEMU 自带 OpenSBI 固件(S 模式 @0x80200000)
- 不要改为 `-bios none`(会跳到 0x80000000 而非内核入口)

## CI(CI 等价于本地 make)

- 编译(dev + release)→ clippy → fmt → 默认 CPU 冒烟 → SMP 冒烟 → RVA23 job(`-cpu max` + clippy/fmt)

## 预期启动输出

```
[000000] [INFO ] Ignium 炬元微内核 v0.1.0 booting
[000000] [INFO ] M0: boot ok - arch: riscv64, machine: qemu-virt, hartid=0, fdt=0x87e00000
[000000] [INFO ] M1.5: CPU capabilities: rv64imafdch_zicbom_zicboz_...   # 从 FDT 解析
[000000] [INFO ] M1: buddy allocator selftest ok (114688 KiB managed)
[000000] [INFO ] M1: Sv39 paging ok (identity map, satp root=...)
[000000] [INFO ] M1: kernel heap selftest ok (slab 16B..2KB + page path)
[000041] [INFO ] M1: scheduler selftest ok (cooperative + preemptive)
[000043] [INFO ] M1: sync primitives selftest ok (mutex + condvar)
[000041] [INFO ] M2 T1: user-mode thread ecall ok (user tick=41)
[000043] [INFO ] M2: per-process address space ok (2 proc @ same VA, satp switch, guard page)
[000100] [INFO ] uptime: 100 ticks (1000 ms)
...
```

## 外部 AI 审计

```bash
# 密钥走环境变量或一次性文件,绝不入库、不发模型
IGNIUM_AUDIT_KEY=sk-xxx python3 scripts/ai_audit.py
# 或: python3 scripts/ai_audit.py --key-file /path/to/key
```

- 默认模型 `deepseek-v4-pro`(强制,时/输出不限);报告存 `docs/audit-reports/`
- 每次审计必须**更新提示词**并**完整修复所有发现**,不留尾巴