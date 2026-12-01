# Web3 Bug Bounty & Security Audit Archive

Web3 漏洞赏金与智能合约安全审计资料归档。这里提供「赏金计划」的备份入口，以及可直接复制改写的中英文审计记录和报告模板。

An archive for Web3 bug bounty and smart contract security audit work, with bilingual templates for authorized reviews, remediation verification, and responsible disclosure.

## 备份下载与恢复 · Backup and restore

[下载 2026-12-01 备份 · Download the archive](https://github.com/ZhaZhaBei/web3-bug-bounty/releases/tag/backup-2026-12-01)

在 Release 页的 **Assets** 中下载全部 **107 个分卷（26.74 GB）** 和 `SHA256SUMS.txt`。使用有仓库访问权限的 GitHub 账号下载。解包无需额外密码。

Download all 107 parts and `SHA256SUMS.txt` from the release assets. Run the following from the download directory on macOS with `zstd` installed.

```sh
set -e
set -o pipefail
shasum -a 256 -c SHA256SUMS.txt
mkdir recovered
cat bounty-plan.tar.zst.part-* | zstd -dc | tar -xpf - --mac-metadata --fflags -C recovered
```

恢复后的目录为 `recovered/赏金计划/`。归档保留了文件、目录、符号链接和嵌套 Git 仓库，跳过了 3 个由程序运行时创建的 Unix 套接字。

## 审计记录 · Audit notes

| 字段 · Field | 记录内容 · What to record |
| --- | --- |
| 范围 · Scope | 已获授权的代码、组件和排除项 · Authorized code, components, and exclusions |
| 版本 · Version | 固定的提交、发布版本或日期 · Pinned commit, release, or date |
| 安全属性 · Security property | 系统应维持的权限、资金或状态约束 · Expected authorization, asset, or state invariant |
| 观察与证据 · Observations and evidence | 观察结果、证据引用和待核实项 · Observations, evidence references, and open questions |
| 结论 · Outcome | 已检查的范围、剩余风险和复核状态 · Coverage, residual risk, and review status |

## 漏洞报告 · Finding report

1. **摘要 · Summary** — 用一句话说清楚哪项安全属性受到影响。State which security property is affected.
2. **影响范围 · Affected scope** — 记录受影响的组件、版本和已核实的影响。Identify affected components, versions, and confirmed impact.
3. **观察结果 · Expected and observed behavior** — 分别记录预期行为、实际结果和证据。Record expected behavior, observations, and evidence.
4. **修复 · Remediation** — 写清建议修复、回归测试和复核结果。Describe the proposed fix, regression checks, and verification results.
5. **披露 · Disclosure** — 通过项目指定的私密通道提交，并记录状态与下一次跟进。Report through the project's designated private channel and record status and follow-up.

## 自愿打赏 · Support

如果这些模板对你有帮助，欢迎自愿打赏，支持后续维护。If you found these templates useful, optional contributions help support their maintenance.

### 银行转账 · Bank transfer

- **AUD** — Commonwealth Bank of Australia · 户名 / Account holder: **DING WENYU**
  - BSB: `062-010`
  - 账号 / Account number: `11557761`
- **CNY** — 中国工商银行 · 户名 / Account holder: **丁文彧**
  - 卡号 / Account number: `6222024301096874753`

### 链上转账 · On-chain transfer

发送前请核对资产、网络和地址。Verify the asset, network, and address before sending.

| 网络 · Network | 收款地址 · Address |
| --- | --- |
| Ethereum | `0x66705294065651b9962f2152d04a6641fa0a897a` |
| X Layer | `0x66705294065651b9962f2152d04a6641fa0a897a` |
| Robinhood Chain | `0x66705294065651b9962f2152d04a6641fa0a897a` |
| Arc | `0x66705294065651b9962f2152d04a6641fa0a897a` |
| Solana | `J8SVKisY8ipEuu5fLw81DSnR4FqrtcmKpckt6Gb7nMt7` |
| TRON | `TAdx4KmD7xyFBxYsxxDYb3qFpHThqGx6Q2` |
| Bitcoin (Taproot) | `bc1pdwmx8emey3xe5fmw9nscc76qgw8akh8lyn5yr9edf5vr425n60zqd27f4d` |
| Bitcoin (Legacy) | `18WQVzAm8VrtWDvbeFxq9NQu32ap5hUVkD` |
| Bitcoin (Nested SegWit) | `3FtJkyPDaUzuJNpcNvkkBD1zYkjZDv2mfQ` |
| Bitcoin (Native SegWit) | `bc1qg9fqe53vn7k5hfahsecax5d4nsngrxy3fpxn8g` |
