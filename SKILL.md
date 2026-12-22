---
name: samepage
description: >-
  Keep any AI coding or desktop Agent on the same page across new chats without
  losing context, wasting tokens, or repeating yourself. Works with Antigravity,
  Claude Code, Codex, and Cursor using 3 plain Markdown files (AGENTS.md, status
  handoff, and conventions) plus 4 daily workflows: initialize, catch up in 10s,
  handoff before a new chat, and capture new rules.
  Trigger examples: "用 samepage 初始化", "给这个文件夹建记忆", "对齐一下进度",
  "更新项目进度", "准备开新对话", "沉淀进项目规范", "init samepage", "catch up", "handoff".
---

# SamePage｜跨新对话零失忆的项目记忆与交接 Skill

`samepage` 用于将任意项目文件夹（内容创作、个人笔记、剪辑、副业、代码开发、调研整理等）改造成“**随时开新对话也不失忆、不卡顿、省额度**”的轻量 Agent 工作区。全套文件均为纯文本 Markdown，兼容 Antigravity、Claude Code、Codex、Cursor 等桌面 Agent。

---

## 核心架构：3 个本地文件 + 多工具兼容入口

文件名默认随用户对话语言自适应（中文项目用中文文件名；英文项目用 `STATUS.md` / `CONVENTIONS.md`），入口统一以 `AGENTS.md` 为唯一真相源：

1. **`AGENTS.md`（项目总大脑 · 自动加载，控制在 1 页纸以内）**
   - 放在项目根目录，只写 4 件事：项目定位与核心目标、绝对红线与隐私边界、干活前必读文件指针、阶段结束提醒更新进度与开新对话。
   - **多工具兼容入口（零重复维护）**：如果检测到用户同时使用 Claude Code 或 Cursor，仅生成一个 2–3 行的指针文件（例如 `CLAUDE.md` 只写 `Read and strictly follow AGENTS.md first.`），严禁复制两份规则各自维护。
2. **`项目状态与进度.md` / `STATUS.md`（动态交接单 · 随做随更，上限 150 行）**
   - 只记**会变的状态**：当前阶段、已完成产出与路径、待办排期、近期关键决策与踩坑结论。
   - **防膨胀自动归档**：超出 150 行时，将已完成的旧流水移入 `archive/历史进度归档.md`（或 `archive/status-archive.md`），确保活跃交接单始终一屏可读、历史记录不丢失。
3. **`规范与偏好.md` / `CONVENTIONS.md`（长期手艺库 · 越用越准）**
   - 只记**长期不变的标准**：语气风格、禁用表达、命名规则、目录结构、交付模板与避坑清单。
   - **去重原则**：如果某些通用标准已存在于用户的全局 Skill（如个人写作风格 skill、通用审校 skill 等），在 `AGENTS.md` 中直接指向该 Skill 路径，不要重复抄写。

---

## 安全与事实护栏（所有模式强制生效）

1. **只记已验证事实**：交接单中**严禁**把“计划要做”写成“已完成”；只有本轮已落盘或经用户确认的结果才标为已完成，其余一律标为 `待办`。
2. **自动脱敏防泄露**：**严禁**将 API Key、账号密码、Token、银行卡/证件号或私人资金余额写入任何记忆文件，避免用户同步网盘或推送 GitHub 时泄露隐私。

---

## 4 大标准执行模式

### 模式 1｜新项目初始化（触发：“用 samepage 初始化 / 给这个文件夹建记忆 / init samepage”）
1. **先盘点现场**：快速扫描项目根目录结构和已有核心文档，判断项目类型、对话语言（中文或英文），以及是否已有 `AGENTS.md`、`CLAUDE.md` 或关联全局 Skill。
2. **缺啥问啥（最多 2–3 个问题）**：如果目录看不出项目目标或红线，用极简的 2–3 个问题确认；若上下文已明确，直接给出极简方案，确认后落盘。
3. **一次建齐三件套**：
   - 写入精简版 `AGENTS.md`（强制包含“聊进度前先读状态交接单”“做交付前先读规范与偏好或对应 Skill”）。
   - 如用户需要兼容 Claude Code，顺手生成 2 行指针文件 `CLAUDE.md`。
   - 写入初始 `项目状态与进度.md`（或 `STATUS.md`，只写扫描到的真实文件，严禁编造进度）。
   - 若无对应全局 Skill，写入 `规范与偏好.md`（或 `CONVENTIONS.md`）初稿。
4. **交付结果**：列出已创建/更新的文件路径，提示用户以后可随时放心开新对话。

### 模式 2｜新对话 10 秒快速对齐（触发：“对齐一下进度 / 接着干 / catch up / samepage”）
1. **轻量读取**：仅读取 `AGENTS.md` 和 `项目状态与进度.md`（不盲目通读全目录文件）。
2. **5 行极简复述**：用不超过 5 行向用户汇报：
   - 当前所处阶段与最近刚完成的事；
   - 排在最前面的下一步待办；
   - 是否有阻塞或待确认事项。
3. **先对齐再动手**：简短确认“我们今天从哪一步开始？”，避免未对齐就直接大改文件。

### 模式 3｜阶段交接更新（触发：“更新项目进度 / 准备开新对话 / handoff”）
1. 读取当前项目的 `项目状态与进度.md`（或 `STATUS.md`）。
2. 将本轮对话中**已确认完成**的产出、真实数据、关键决定和下一步待办同步写入，更新顶部时间戳；遵守“只记已验证事实”与“自动脱敏”护栏。
3. 检查行数：若超过 150 行，自动将较早的已完成流水压缩归档到 `archive/历史进度归档.md`（或 `archive/status-archive.md`）。
4. 输出简洁的更新摘要，提示用户现在可以放心关闭旧窗口、开启全新对话。

### 模式 4｜新标准沉淀（触发：“沉淀进项目规范 / 以后按这个标准 / save convention”）
1. 提炼本轮对话中用户明确认可的新规则（例如：新的语气偏好、禁用句式、配图比例、目录命名或避坑红线）。
2. 判断归属：当前项目专属的写入 `规范与偏好.md`（极重要红线同步补入 `AGENTS.md`）；跨项目个人偏好的提示写入对应全局 Skill。
3. 输出简洁的改动摘要，确认后续所有新对话永久生效。
