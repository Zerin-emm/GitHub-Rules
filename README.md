# GitHub 仓库规则（GitHub-Rules）

个人 GitHub 仓库使用与维护规范的唯一来源（Single Source of Truth）。其他仓库或 AI 全局规则只通过链接引用本仓库，不复制规则正文。

## 规则目录

| 规则 | 适用场景 | 规则原文 |
| --- | --- | --- |
| 归档仓库的 README 头部提示 | 准备将 GitHub 仓库设为归档（Archive）状态时 | [rules/archive-readme.md](rules/archive-readme.md) |
| 项目 README 编写标准 | 新建或重构仓库 README，引用标准仓库 `Best-README-Template` 作为模板基准时 | [rules/readme-standard.md](rules/readme-standard.md) |

## 使用方式

- **人工查阅**：直接点击上表中的“规则原文”链接查看并复制模板代码块。
- **接入 Agent（复制即用）**：**不要只把裸 URL 粘给 AI**，Agent 无法从链接本身判断该何时使用、如何使用。请把下面完整的 Markdown 指令块复制到你的 Agent 全局规则文件（如 `AGENTS.md`）或系统提示词中，可按需单条复制或两条一起复制：

关于归档规则（整段复制）：

```markdown
关于归档仓库 README 规则
请在准备归档 GitHub 仓库或修改归档仓库 README 时，先读取并严格遵守以下规则（若读取失败请先告知我）：
https://raw.githubusercontent.com/Zerin-emm/GitHub-Rules/main/rules/archive-readme.md
```

关于 README 编写标准规则（整段复制）：

```markdown
关于项目 README 编写标准
请在新建或修改仓库 README 时，先读取并严格遵守以下规则，并通过规则内链接获取最新模板（若读取失败请先告知我）：
https://raw.githubusercontent.com/Zerin-emm/GitHub-Rules/main/rules/readme-standard.md
```

上述指令里的链接统一使用 `main` 分支而非固定 commit 哈希，因此规则文件更新后，所有已粘贴的指令无需改动即可获取最新规则。

## 维护约定

- 每条独立规则放在 `rules/` 目录下的单独 Markdown 文件中，并在上方“规则目录”表登记一行。
- 修改已有规则时直接更新对应文件，保持单一来源。

## 许可证

本仓库的规则文本基于 Apache License 2.0 许可证开源，详细信息请参阅 `LICENSE` 文件。
