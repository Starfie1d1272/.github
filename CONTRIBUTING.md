# 贡献指南 / Contributing

感谢你对项目的关注。

本文件提供适用于 [@Starfie1d1272](https://github.com/Starfie1d1272) 旗下仓库的通用贡献原则。具体仓库如果提供了自己的贡献指南，请以仓库自己的说明为准。

## 语言

Issue、Pull Request 和讨论均可使用**中文或英文**。

建议在同一个 Issue 或 Pull Request 中尽量使用一种主要语言，代码、API 名称、技术术语和专有名词无需强制翻译。

如果具体仓库已有明确的语言约定，请遵循仓库自身规范。

## 提交 Issue 前

请先：

1. 简单搜索已有 Issue，避免明显重复；
2. 确认问题与当前仓库有关；
3. 尽可能提供可以帮助理解和复现问题的信息；
4. 安全漏洞不要直接通过普通公开 Issue 披露，参见 `SECURITY.md`。

如果当前仓库是其他项目的 Fork：

- 上游本身存在的问题通常应提交到上游仓库；
- 只有与本 Fork 特有修改有关的问题才适合在这里报告。

## Pull Request

Pull Request 应尽量保持**范围明确、目的单一、可以独立审查**。

推荐在 PR 中说明：

### 为什么 / Why

为什么需要这个修改？解决了什么问题？

### 改动 / Changes

具体修改了哪些内容？

### 验证 / Validation

通过什么测试、检查、构建或人工验证证明修改有效？

### 明确未改 / Intentionally unchanged

有哪些相邻问题、功能或行为是有意保持不变的？

如果这一部分没有特殊内容，可以写 `None`。

### 标题 / Title

When a repository opts into the shared PR-title workflow, use `type(scope)!: summary` (scope and `!` are optional). Allowed types are `feat`, `fix`, `refactor`, `docs`, `ci`, `chore`, `test`, `perf`, `build`, `release`, and `revert`. The same format accepts Renovate titles such as `chore(deps): update dependency …`.

仓库主动启用共享 PR 标题检查时，标题使用 `type(scope)!: 简短说明`（scope 和 `!` 可选）。允许类型：`feat`、`fix`、`refactor`、`docs`、`ci`、`chore`、`test`、`perf`、`build`、`release`、`revert`。Renovate 常见标题如 `chore(deps): update dependency …` 也符合该格式。

## 修改原则

请尽量：

- 避免在一个 PR 中混入无关重构；
- 避免无意义的大范围格式化；
- 遵循仓库已有的代码、目录和命名风格；
- 对行为变化补充必要的测试或验证；
- 对用户可见行为变化更新相应文档；
- 不提交密码、Token、私钥、Cookie 或其他秘密信息。

如果修改 GitHub Actions workflow：

- 第三方 Action 应使用完整 Commit SHA 固定版本；
- 不应为了方便改回可变的 `@main`、`@master` 或 `@vN` 引用；
- 权限应遵循最小权限原则。

## AI / Agent 辅助贡献

可以使用 AI 或其他 Agent 辅助开发、测试、审查和文档编写。

无论修改是否由 Agent 生成，提交者仍应：

- 理解并审查最终 Diff；
- 对修改的正确性负责；
- 提供真实的验证结果；
- 不提交未经检查的批量生成内容；
- 不把秘密信息或不应公开的数据提供给不适当的工具。

AI 辅助本身不需要特别标记，除非具体仓库另有要求。

---

# Contributing

Issues and pull requests are welcome in either Chinese or English.

Please keep changes focused and reviewable. Pull requests should normally explain:

- **Why** the change is needed;
- **Changes** made;
- **Validation** performed;
- anything **Intentionally unchanged**.

Avoid unrelated refactors and formatting churn. Follow the repository's existing conventions and never commit secrets.

For GitHub Actions changes, third-party actions should be pinned to full commit SHAs.

AI-assisted contributions are welcome, but contributors remain responsible for reviewing the final diff and validating the result.

For forks, issues that also exist upstream should normally be reported to the upstream project.
