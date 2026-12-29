# .github

这是 [@Starfie1d1272](https://github.com/Starfie1d1272) 旗下仓库使用的默认社区规范与贡献模板。

这里的文件为账户级默认配置。对于没有提供自身对应文件的仓库，GitHub 会使用这里的默认版本；如果某个仓库存在自己的 `SECURITY.md`、`CONTRIBUTING.md` 或 Issue / Pull Request 模板，则以仓库自己的配置为准。

## 默认内容

- `SECURITY.md` — 安全问题报告方式
- `CONTRIBUTING.md` — 通用贡献指南
- `PULL_REQUEST_TEMPLATE.md` — Pull Request 默认模板
- `.github/ISSUE_TEMPLATE/bug_report.yml` — Bug 报告表单
- `.github/ISSUE_TEMPLATE/feature_request.yml` — 功能建议表单

这些默认规则尽量保持通用和轻量。特定项目可以根据自己的技术栈、研究目的或协作方式覆盖它们。

## 可选工作流：PR 标题校验 / Optional workflow: PR title validation

`.github/workflows/pr-title.yml` is a reusable workflow, not an automatically applied account-wide rule. A repository opts in by calling it from its own `pull_request` workflow. The caller chooses its PR events; this workflow does not force changes through PRs or configure a required status check. Whether the check is required remains a decision in that repository's branch rules.

`.github/workflows/pr-title.yml` 是可选的可复用工作流，不会自动成为账号级规则。仓库需要在自己的 `pull_request` 工作流中显式调用它，并自行选择触发事件；本工作流不会强制所有修改走 PR，也不会自动把状态检查设为必需。是否要求该检查由调用仓库自己的分支规则决定。

Example caller (pin `uses` to the reviewed full commit SHA after this workflow is merged):

```yaml
name: PR title
on:
  pull_request:
    types: [opened, edited, reopened, synchronize]
permissions: {}
jobs:
  pr-title:
    uses: Starfie1d1272/.github/.github/workflows/pr-title.yml@<reviewed-full-commit-sha>
    with:
      title: ${{ github.event.pull_request.title }}
```

## Language

中文是这些默认文件的主要语言。

Issues、Pull Requests 和贡献内容均可使用中文或英文；对于公开项目，关键的安全和贡献说明同时提供英文版本，以便不同语言的贡献者使用。

---

This repository contains the default community health files and contribution templates for repositories maintained under [@Starfie1d1272](https://github.com/Starfie1d1272).

Chinese is the primary language. English is also welcome for issues, pull requests, and contributions.

Repository-specific policies and templates take precedence over these defaults.
