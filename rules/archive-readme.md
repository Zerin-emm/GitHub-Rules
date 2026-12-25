# 归档仓库的 README 头部提示

仓库归档时，在 `README.md` 的**标题正下方**插入 GitHub 警告块；仅当仓库存在英文 README（如 `README.en.md`）时，才需要同步插入英文版本。

## 最小模板（必选）

中文：

```markdown
> [!WARNING]
> **本仓库已归档，不再维护。**
```

English（仅当仓库存在英文 README 时；没有则忽略）：

```markdown
> [!WARNING]
> **This repository is archived and no longer maintained.**
```

格式：`> [!WARNING]` 单独一行，下一行紧跟 `> **…**`（GitHub 渲染为警告提示框）。

## 可选补充（不是必填）

在最小模板下方加空引用行 `>`，再接补充段落；不适用就整段省略。可写：

- **原因**：一句话说明为什么归档。
- **替代方案 / 新地址**：替代项目链接，或“后续在 `<新仓库>` 继续”。
- **操作指引**：迁移、安装命令，用反引号包裹。

```markdown
> [!WARNING]
> **本仓库已归档，不再维护。**
>
> <可选：一句话原因>。<可选：替代方案/链接，或命令 `…`。>
```

## 写法要点

- 最小两行始终保留，不要为了套模板编造原因或替代方案。
- 提交信息用 `docs: …`。

## 执行顺序（重要）

1. **先写入并推送**：先把警告块插入 README 并提交推送（提交信息遵循 `docs: …`）。
2. **再执行归档**：最后才去 GitHub 仓库设置中点击 Archive。
   - 原因：GitHub 仓库一旦被归档（Archive）会变为**只读**，归档后无法再直接推送提交修改 README。
   - 如果仓库已经被归档：需要临时取消归档（Unarchive）→ 推送 README 警告块 → 再次归档。

## 接入 Agent（复制即用指令）

将下面整段指令复制到 Agent 的全局规则文件（如 `AGENTS.md`）或系统提示词中即可生效（不要只复制裸链接）：

```markdown
关于归档仓库 README 规则
请在准备归档 GitHub 仓库或修改归档仓库 README 时，先读取并严格遵守以下规则（若读取失败请先告知我）：
https://raw.githubusercontent.com/Zerin-emm/GitHub-Rules/main/rules/archive-readme.md
```
