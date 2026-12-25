# GitHub 仓库规则（GitHub-Rules）

个人 GitHub 仓库使用与维护规范的唯一来源（Single Source of Truth）。其他仓库或 AI 全局规则只通过链接引用本仓库，不复制规则正文。

## 规则目录

| 规则 | 适用场景 | 规则原文 |
| --- | --- | --- |
| 归档仓库的 README 头部提示 | 准备将 GitHub 仓库设为归档（Archive）状态时 | [rules/archive-readme.md](rules/archive-readme.md) |
| 项目 README 编写标准 | 新建或重构仓库 README，引用标准仓库 `Best-README-Template` 作为模板基准时 | [rules/readme-standard.md](rules/readme-standard.md) |

## 使用方式

- **人工查阅**：直接点击上表中的文件链接查看并复制代码块。
- **AI 自动遵循**：在全局规则文件（如 `AGENTS.md`）中引用规则的 raw 地址，让 AI 执行相关任务前读取最新内容：

  ```text
  https://raw.githubusercontent.com/Zerin-emm/GitHub-Rules/main/rules/archive-readme.md
  https://raw.githubusercontent.com/Zerin-emm/GitHub-Rules/main/rules/readme-standard.md
  ```

  注意链接中使用分支名 `main`，不要锁定到某个 commit 哈希，这样规则更新后所有引用处自动获取最新版。

## 维护约定

- 每条独立规则放在 `rules/` 目录下的单独 Markdown 文件中，并在上方“规则目录”表登记一行。
- 修改已有规则时直接更新对应文件，保持单一来源。

## 许可证

本仓库的规则文本基于 Apache License 2.0 许可证开源，详细信息请参阅 `LICENSE` 文件。
