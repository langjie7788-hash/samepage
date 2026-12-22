# samepage

> Keep your AI Agent on the same page across new chats — zero code, 3 plain Markdown files, works with Antigravity (AGY), Claude Code, Codex, and Cursor.
>
> 让桌面 AI Agent 跨新对话永不失忆、随时放心开新窗口省额度的 3 文件轻量记忆方案与开源 Skill。

---

## 解决什么问题？

用桌面 AI Agent 推进长期项目时，最常遇到一个两难：
- **不关旧对话**：上下文越滚越大，响应变慢、额度消耗变快，AI 还会开始忘掉前面的规矩；
- **开新对话**：AI 瞬间失忆，每次都要重新交代背景、进度和偏好。

`samepage` 用 3 个极简本地 Markdown 文件把项目记忆留在你自己的硬盘里，随时交接、10 秒对齐。

```text
你的项目文件夹/
├── AGENTS.md           # 项目总大脑（自动加载，控制在 1 页纸）
├── CLAUDE.md           # 可选：2 行指针文件，给 Claude Code 共用同一份规则
├── 项目状态与进度.md    # 动态交接单（只记会变的状态，超 150 行自动归档）
├── 规范与偏好.md        # 长期手艺库（只记不变的标准与禁用项）
└── archive/            # 自动生成的历史进度归档（不丢记录、不撑爆上下文）
```

---

## 日常只记 4 句口令

1. **新项目建档**：`用 samepage 给这个文件夹初始化`（或 `init samepage`）
2. **新对话 10 秒对齐**：`对齐一下进度`（或 `catch up`）
3. **阶段结束交接**：`更新项目进度，准备开新对话`（或 `handoff`）
4. **把新规矩定下来**：`把刚才这个标准沉淀进项目规范`（或 `save convention`）

---

## 怎么安装（2 种方式）

### 方式 A｜最省事：直接让你的 Agent 自己装
把本仓库链接发给 Antigravity / Claude Code / Codex，说一句：
> “帮我把这个仓库里的 `SKILL.md` 安装成全局 skill `samepage`。”

### 方式 B｜手动安装 / 直接用模板
- **装成 Skill**：把本仓库的 `SKILL.md` 复制到你的全局 skills 目录（例如 Antigravity 为 `~/.gemini/config/skills/samepage/SKILL.md`，Claude Code 为 `~/.claude/skills/samepage/SKILL.md`）。
- **不想装 Skill**：直接把 `templates/` 目录里的 3 个 Markdown 模板复制到你的项目文件夹里，按注释填几行字即可立刻生效。

---

## 设计原则

- **纯文本、不绑死软件**：换哪家 AI 工具打开同一个文件夹都能无缝接手。
- **单真相源**：永远只维护 `AGENTS.md`，其他工具只用 2 行指针指向它。
- **防幻觉与防泄露**：只记录已验证落盘的结果，严禁写入密钥、密码和个人敏感财务信息。

---

## Author

Created by **Will** (`@WillDiary95`) · [License: MIT](./LICENSE)
