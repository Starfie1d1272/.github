# 安全政策 / Security Policy

## 报告安全问题

如果你发现了可能影响本仓库安全的问题，请不要在公开 Issue、Discussion 或 Pull Request 中直接披露漏洞细节、利用代码、密钥或其他敏感信息。

### 推荐的报告方式

1. 如果仓库启用了 GitHub Private Vulnerability Reporting，请优先通过仓库的 **Security** 页面私下报告漏洞。
2. 如果没有可用的私密报告渠道，可以通过仓库 README 或维护者 GitHub Profile 中提供的联系方式联系维护者。
3. 如果暂时找不到合适的私密联系方式，可以创建一个**不包含漏洞技术细节**的公开 Issue，说明希望建立私密沟通渠道。

报告中最好包含：

- 受影响的仓库；
- 受影响的版本、Release 或 Commit；
- 问题的简要描述；
- 可复现步骤；
- 潜在影响；
- 必要时提供最小化的 PoC、日志或截图；
- 已知的缓解或修复建议（如果有）。

请不要提交真实凭据、访问令牌、私钥或其他不必要的敏感数据。

## 支持范围

不同仓库的维护状态不同。

除非仓库自身另有说明，安全修复通常仅针对当前仍在维护的默认分支和最新版本。已经归档或明确停止维护的项目不保证继续获得安全更新。

## Fork 仓库

本账户下可能包含其他项目的 Fork。

如果问题同时存在于上游项目中，请优先按照**上游项目自己的安全政策**向上游维护者报告。

只有当安全问题由本 Fork 特有的修改、配置或新增代码引入时，才应将其视为本 Fork 的安全问题。

## 负责任披露

在问题得到合理确认和修复机会之前，请避免公开披露可能导致实际风险的漏洞细节。

---

# Security Policy

Please do not disclose vulnerability details, exploit code, credentials, or other sensitive information in public issues, discussions, or pull requests.

If GitHub Private Vulnerability Reporting is available for the repository, please use it as the preferred reporting channel.

Otherwise, use a private contact method listed in the repository README or the maintainer's GitHub profile. If no private channel is available, you may open a public issue **without technical vulnerability details** and request a private communication channel.

Please include, where applicable:

- the affected repository;
- the affected release, version, or commit;
- reproduction steps;
- potential impact;
- minimal proof-of-concept information;
- relevant logs or screenshots;
- possible mitigations.

Do not submit real credentials, access tokens, private keys, or unnecessary sensitive data.

## Forks

If the repository is a fork and the vulnerability also affects the upstream project, please report it according to the upstream project's security policy.

Reports should be directed here only when the vulnerability is specific to changes maintained in this fork.

## Supported versions

Unless a repository states otherwise, security fixes generally target the currently maintained default branch and latest release.
