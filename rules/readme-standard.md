# 项目 README 编写标准

编写新仓库的 README，或重构已有仓库的 README 时，统一以标准仓库 **`Zerin-emm/Best-README-Template`** 为模板基准。

本规则**不复制模板正文**，只规定模板来源与套用要求；模板的具体结构、排版和徽章写法始终以标准仓库的最新内容为准。

## 标准来源（引用链接）

- 标准仓库主页：https://github.com/Zerin-emm/Best-README-Template
- 中文模板 `README.md`（AI/脚本直读地址）：
  https://raw.githubusercontent.com/Zerin-emm/Best-README-Template/main/README.md
- 英文模板 `README.en.md`（AI/脚本直读地址）：
  https://raw.githubusercontent.com/Zerin-emm/Best-README-Template/main/README.en.md
- 配套双语 Issue 模板目录：
  https://github.com/Zerin-emm/Best-README-Template/tree/main/.github/ISSUE_TEMPLATE

> 引用链接统一使用 `main` 分支，不锁定 commit 哈希，确保获取的是标准仓库的最新模板。AI 执行本规则时，应优先从上述 raw 地址读取最新模板，而不是凭记忆默写结构。

## 套用规则

1. **保护已有内容**：目标仓库已有 README 时，先读取原文件；如需覆盖或重写，先备份或将原有项目信息合并进新模板，不直接丢弃用户内容。
2. **复制模板文件**：默认使用 `README.md` 作为中文主模板；目标仓库需要英文版时，同步复制 `README.en.md`。
3. **全局替换仓库占位符**：将 `github_username/repo_name` 替换为目标仓库实际的 `owner/repo`（例如 `Zerin-emm/my-app`），替换范围包含顶部徽章、仓库跳转、Issues、Releases 链接以及底部引用变量。
4. **替换示例链接与资源（重点检查）**：
   - 顶部**“查看网站 / Visit Website”**在标准模板中默认指向模板仓库自己的演示站，套用到具体项目时必须改成目标项目的网站地址；没有官网则询问用户是删除该链接还是保留占位（链接文字支持纯文本时不带跳转）。
   - 顶部**“查看演示 / View Demo”**默认是 `https://example.com` 占位，需替换为真实演示地址（截图、视频或在线 Demo）；无演示则按用户意愿删除或保留待填。
   - 替换项目 Logo（`images/logo.png`）和界面截图（`images/screenshot.png`）路径或文件，确保相对路径在目标仓库中真实存在。
5. **替换正文占位内容**：修改标题“项目名称 / Project Name”、一句话简介、项目简介与核心功能、技术栈表格与徽章、安装命令、使用示例/参数表、构建打包命令、路线图、联系方式、许可证说明和致谢列表；用不到的占位小节按实际删减。
6. **语言切换一致性**：语言切换使用相对链接（`README.md` 与 `README.en.md`），保持相对链接原样；中英文两份 README 同时使用时，章节结构、功能说明和链接目标保持一致，不要只更新其中一份。
7. **许可证一致**：标准模板默认 Apache License 2.0 且引用根目录 `LICENSE` 文件。若目标仓库采用其他许可证（如 MIT），必须同步修改 README 许可证段落文字，并确保仓库许可证文件内容一致，不能只改徽章或文字。
8. **同步目录锚点**：增删或改名章节后，同步更新顶部 `<details>` 目录中的跳转链接（中文标题对应中文锚点，英文标题对应小写连字符锚点），并保留 `back to top` / `返回顶部` 链接可用的 `<a id="readme-top"></a>` 锚点。
9. **保持纯模板与已填充实例的区别**：在本规则仓库或其他仓库引用标准时，只引用链接；不要为了“符合标准”把通用的 `github_username/repo_name` 占位写进一个已经明确归属真实项目的仓库里。

## 与其他规则配合

- 若目标仓库正在执行 GitHub 归档操作，README 除了按本标准整理外，还必须额外遵循同目录下的[《归档仓库的 README 头部提示》](archive-readme.md)，在标题正下方插入归档警告块。
- 调整模板本身的通用结构或占位符设计时，先修改标准仓库 `Best-README-Template`，本规则文件无需跟着复制改动。

## 提交信息

- 编写或更新 README 的提交信息统一使用：`docs: …`（例如 `docs: 按标准模板重写项目 README`）。

## 接入 Agent（复制即用指令）

将下面整段指令复制到 Agent 的全局规则文件（如 `AGENTS.md`）或系统提示词中即可生效（不要只复制裸链接）：

```markdown
关于项目 README 编写标准
当用户要求新建 README、重写 README、按统一标准整理 README 或检查 README 规范性时，严格执行以下流程：
1. 先通过工具获取规则最新原文：https://raw.githubusercontent.com/Zerin-emm/GitHub-Rules/main/rules/readme-standard.md
2. 按规则原文指引，继续从规则内给出的 raw 地址读取标准仓库 Best-README-Template 的最新 README.md（需要英文版时同时读取 README.en.md），不要凭记忆默写模板结构。
3. 按规则套用模板：全局替换占位符为真实仓库路径，检查并替换网站/演示链接与 Logo/截图路径，保护目标仓库原有 README 的有效内容；遇到关键信息缺失时先询问用户，不要编造功能参数。
4. 若规则文件或标准模板链接读取失败，暂停执行并明确告知用户失败的链接与原因。
5. 完成修改后同步检查目录锚点和中英文内容一致性；执行 Git 提交时提交信息使用 docs: …。
```
