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
关于 GitHub 归档仓库 README 规则
当用户要求归档某个 GitHub 仓库、给已归档仓库补充 README 提示，或准备将仓库设为只读归档状态时，严格执行以下流程：
1. 先通过网页抓取/文件读取工具获取规则最新原文：https://raw.githubusercontent.com/Zerin-emm/GitHub-Rules/main/rules/archive-readme.md
2. 获取成功后，逐条按原文规定的模板格式、插入位置和中英文条件修改 README；仅当仓库存在英文 README（如 README.en.md）时才同步插入英文警告块，且位置在标题正下方。
3. 若链接读取失败或内容为空，停止操作并向用户说明原因，禁止凭记忆编造警告格式、归档原因或替代方案。
4. 时序硬约束：先将修改后的 README 提交并推送（提交信息使用 docs: …），再执行 GitHub 归档（Archive）；若仓库已经是只读归档状态无法推送，先向用户确认后临时取消归档，完成推送后再重新归档。
```

关于 README 编写标准规则（整段复制）：

```markdown
关于项目 README 编写标准
当用户要求新建 README、重写 README、按统一标准整理 README 或检查 README 规范性时，严格执行以下流程：
1. 先通过工具获取规则最新原文：https://raw.githubusercontent.com/Zerin-emm/GitHub-Rules/main/rules/readme-standard.md
2. 按规则原文指引，继续从规则内给出的 raw 地址读取标准仓库 Best-README-Template 的最新 README.md（需要英文版时同时读取 README.en.md），不要凭记忆默写模板结构。
3. 按规则套用模板：全局替换占位符为真实仓库路径，检查并替换网站/演示链接与 Logo/截图路径，保护目标仓库原有 README 的有效内容；遇到关键信息缺失时先询问用户，不要编造功能参数。
4. 若规则文件或标准模板链接读取失败，暂停执行并明确告知用户失败的链接与原因。
5. 完成修改后同步检查目录锚点和中英文内容一致性；执行 Git 提交时提交信息使用 docs: …。
```

上述指令里的链接统一使用 `main` 分支而非固定 commit 哈希，因此规则文件更新后，所有已粘贴的指令无需改动即可获取最新规则。

## 维护约定

- 每条独立规则放在 `rules/` 目录下的单独 Markdown 文件中，并在上方“规则目录”表登记一行。
- 修改已有规则时直接更新对应文件，保持单一来源。

## 许可证

本仓库的规则文本基于 Apache License 2.0 许可证开源，详细信息请参阅 `LICENSE` 文件。
