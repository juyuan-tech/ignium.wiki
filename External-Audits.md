# 外部 AI 审计

## 流程

1. 每次审计**前必须更新提示词**(`scripts/ai_audit.py` 中的 INSTRUCTIONS),反映当前代码状态与已修复项
2. 使用 **deepseek-v4-pro**(不可更换),**不限制时间与输出**
3. 审计完成后**完整修复所有发现**,不留尾巴
4. 报告存档 `docs/audit-reports/<时间戳>-<模型>.md`

## 现状

仓库已完成多轮外部审计,每轮发现均已处置。审计历史见 `docs/audit-reports/`。

## 安全模型覆盖

- 内存安全:UB、unsafe 使用、指针算术、整数溢出、越界
- 控制流/状态机:引导序列、panic 路径、调度器状态机(Ready/Running/Blocked/Exited + ctx_valid/frame_valid 双协议)
- 并发/重入:原子序、ISR 日志零分配约束、锁序(WAITERS→SCHED→HEAP 无环)、丢失唤醒
- 威胁模型:恶意引导器、FDT 解析容错、寄存器/CSR 滥用
- 构建/复现:链接脚本、孤儿段、工具链漂移、CI、debug/release 分歧
- 真机隐藏 bug:时序、缓存、MMIO fence、SBI vs SSTC

## 密钥安全

- API 密钥只走环境变量 `IGNIUM_AUDIT_KEY` 或一次性 `--key-file`
- 密钥**绝不入库、绝不发给模型**
- 建议长期密钥放仓库外,如 `%TEMP%\opencode\audit-key.txt`