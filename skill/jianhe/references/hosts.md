# 跨宿主能力与信号画像矩阵（Host Profiles）

本文件集中维护 Jianhe 已核实的宿主投影入口（L0/L1/L2）、物理预算上限、会话存储路径与内部信号去重规则，使核心契约与主流程保持宿主无关。每次执行时仍须核对用户本机实际版本与配置覆盖项，将实测版本与缺口记入当次 `log.md`。

## 1. 核对基准声明

- **2026-11-03 核对基准**：Pi `1.5.0` 随包文档、Codex CLI `0.163.0`、Claude Code `2.1.312` 官方在线文档/上游源码及各一份本地记录结构样本（未复制私人内容）：
  - Pi：[会话格式](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/session-format.md)、[环境变量](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/environment-variables.md)。
  - Codex：[配置与 CODEX_HOME](https://developers.openai.com/codex/config-advanced/)、[rollout 存储](https://github.com/openai/codex/blob/main/codex-rs/rollout/src/recorder.rs)、[协议元数据](https://github.com/openai/codex/blob/main/codex-rs/protocol/src/protocol.rs)。
  - Claude Code：[会话存储](https://code.claude.com/docs/en/sessions)、[子代理记录](https://code.claude.com/docs/en/sub-agents)（官方声明内部 JSONL 会随版本演进）。
- **2026-11-30 新增核对基准**：Google Antigravity CLI（`agy`）`1.5.20` 本机帮助与随包内置规范（`agy-customizations`、`antigravity-guide`、`conversations`）及本会话 `transcript.jsonl` 实测结构；官方站点镜像：`https://antigravity.google/docs/{skills,rules,hooks,permissions,sandbox}.md`（Antigravity 2.0 桌面端与 IDE 端目录源自随包规范声明，实机行为遇差异以现场为准）。

---

## 2. 四宿主投影入口与预算矩阵（`Core → Host` 编译参考）

Windows 原生环境将 `~` 解析为 `%USERPROFILE%`；WSL 的 Linux `$HOME` 与 Windows 用户目录分开看待，不默认等同。

| 宿主 | L0 执行层门禁（Hooks / 权限 / 沙箱） | L1 渐进披露层（Skills / 子代理） | L2 常驻规则入口与已知物理预算 |
| --- | --- | --- | --- |
| **Antigravity (`agy`)** | `.agents/hooks.json` 或 `~/.gemini/config/hooks.json`（支持 `SessionStart`、`PreToolUse`、`PostToolUse`、`PreInvocation`、`PostInvocation`、`Stop`；公开文档载明 `allow/deny/ask`，`agy 1.5.20` 随包规范另含 `force_ask` 与参数 `overwrite`，以本机版本为准）；沙箱与 CLI `~/.gemini/antigravity-cli/settings.json` | 用户级：`~/.gemini/config/skills/<name>/SKILL.md`、CLI `~/.gemini/antigravity-cli/skills/<name>/SKILL.md` 及兼容目录 `~/.agents/skills/<name>/SKILL.md`；项目级：`.agents/skills/`；**原生免复制声明挂载**：`~/.gemini/config/skills.json` 或 `.agents/skills.json` 的 `"entries": [{"path": "/abs/path/to/parent-dir"}]`（`path` 指向包含技能子文件夹的**父目录**；部分版本不展开 `~` 且 `include_only`/`exclude` 不支持通配符，优先写绝对路径并按本机版本核实）；内置 `invoke_subagent` / `define_subagent` / `run_workflow` | 全局：`~/.gemini/GEMINI.md`、`~/.gemini/config/rules/*.md`；项目：从 `cwd` 向上遍历加载 `GEMINI.md`、`AGENTS.md`、`.agents/rules/*.md`（按真实路径自动去重）。**硬上限：单规则文件 `24,000 bytes`（展开 `@[label](path)` 后超限按行截断）；常驻与全局规则共享 `20,000 tokens` 预算（超限降级为文件路径指针）** |
| **Claude Code** | `settings.json` 中的 `permissions` 与生命周期 `hooks`（如 `PreToolUse`、`PostToolUse`、`Stop` 等，按本机当前版本文档核实） | 用户级：`~/.claude/skills/<name>/SKILL.md`；项目级：`.claude/skills/` 及 `.claude/agents/` 自定义子代理 | 全局：`~/.claude/CLAUDE.md`；项目：`CLAUDE.md`、`.claude/CLAUDE.md` 及 `.claude/rules/*.md`（官方建议保持单文件精简以保遵循度，仍受 Jianhe 默认累计 `≤12 KB` 健康预算约束） |
| **Codex** | `config.toml` 沙箱与审批策略（`sandbox_mode` / `approval_policy`）及原生 `$CODEX_HOME/hooks.json`（按当前 `codex --version` 核实） | 用户级：`~/.agents/skills/<name>/SKILL.md`（或 `$CODEX_HOME/skills/`）；项目级：`.agents/skills/` | 全局：`~/.codex/AGENTS.md`（或 `$CODEX_HOME/AGENTS.md`）；项目：沿目录链分层加载 `AGENTS.md`（受 `config.toml` `project_doc_max_bytes` 累计字节上限约束，默认 `32 KiB`） |
| **Pi** | 扩展钩子与工具权限配置（位于 `~/.pi/agent/`，按当前 Pi 版本核实） | 用户级：`~/.pi/agent/skills/<name>/SKILL.md`；项目级：`.pi/skills/` 或宿主兼容技能目录；子代理与模型组配置 | 全局：`~/.pi/agent/AGENTS.md`；项目：`AGENTS.md`。受 Jianhe 默认 `≤12 KB` 健康预算约束 |

---

## 3. 四宿主会话轨迹定位、去重与精确游标键（`Host → Signal` 读取参考）

### 3.1 位置发现与环境变量覆盖

| 宿主 | 默认会话轨迹位置 | 需核对的路径覆盖、多端区分与留存限制 |
| --- | --- | --- |
| **Antigravity (`agy`)** | `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`（紧凑版）及同目录 `transcript_full.jsonl`（完整版） | **区分三端 `<appDataDir>`**：CLI 为 `~/.gemini/antigravity-cli`、桌面端 Antigravity 2.0 为 `~/.gemini/antigravity`、IDE 为 `~/.gemini/antigravity-ide`。当前运行会话 ID 可由环境变量 `ANTIGRAVITY_CONVERSATION_ID` 取得；运行中语言服务亦提供本地只读 `ConversationService`（`ListConversations` / `GetConversation`，默认过滤归档与子代理会话）。用户执行 `agy conversations clean` 会永久删除旧会话，执行 `agy conversations compact` 会压缩空闲会话并保留备份（核查游标变化） |
| **Pi** | `~/.pi/agent/sessions/` 下的 JSONL 文件 | `PI_CODING_AGENT_DIR`、`PI_CODING_AGENT_SESSION_DIR` 或启动参数可改位置；工具执行环境注入 `PI_SESSION_FILE` / `PI_SESSION_ID`（`--no-session` 时不落盘且为空） |
| **Codex** | `$CODEX_HOME/sessions/`（默认 `~/.codex/sessions/`），历史归档在 `archived_sessions/` | `history.jsonl` 仅作输入线索，未经核对不可当作含完整工具调用的会话轨迹；临时或未落盘会话不可获取 |
| **Claude Code** | `~/.claude/projects/<编码项目目录>/<sessionId>.jsonl` 及 `<sessionId>/subagents/agent-<agentId>.jsonl` | `CLAUDE_CONFIG_DIR` 可改根目录；编码目录名不能直接猜作项目真实路径（须核文件内 `cwd` 等元信息）；严禁为导出历史额外发起 `claude -p` 模型调用 |

### 3.2 记录内部结构、真人输入提取与精确游标键

- **Antigravity (`agy`)**：
  - **两级按需读取**：**始终先读紧凑版 `transcript.jsonl`**；仅当某行含 `"truncated_fields": ["content"]` 且该行属于需核实原话的关键证据时，才按对应 `step_index` / 行号精准读取 `transcript_full.jsonl` 对应单行，严禁无故全量通读 `transcript_full.jsonl`。
  - **真人原话提取与标签剥离**：仅当 `"source": "USER_EXPLICIT"` 且 `"type": "USER_INPUT"` 时代表用户回合。其 `content` 字符串常包含 `<USER_REQUEST>...</USER_REQUEST>` 并拼接 `<ADDITIONAL_METADATA>`（时间戳）、`<USER_SETTINGS_CHANGE>`（模型切换提示）或后台通知——优先提取 `<USER_REQUEST>` 标签内部正文；若特定模式无该外层标签，则剥离上述系统附加块后取剩余用户正文。
  - **子代理关联与游标**：父轨迹中可通过检索 `invoke_subagent` 工具调用及返回结果关联子代理 `conversationId`（或核对 `ConversationService` 元数据中的 `parentConversationId` / `rootConversationId`）；子代理初始 `Prompt` 属委派指令而非真人再次表达。**精确游标键**：`(transcriptPath, conversationId, last_step_index, last_created_at)`。
- **Pi**：
  - 文件头 `type=session` 含 `id`、`cwd`、`version`；普通条目含 `id`、`parentId`、`timestamp`（支持单文件内树状分支，回溯任务时沿 `parentId` 链还原，不把多分支硬拼成直线）。
  - `parentSession` 可能来自用户 `/fork` 或 `/clone`，**单凭该字段不能判定为子代理**。排除 `custom_message`、系统提示、技能展开、`compaction` 与 `branch_summary`；`toolCall` 与 `toolResult` 按调用 ID 配对。**精确游标键**：`(filePath, sessionId, last_entry_id, line_number)`。
- **Codex**：
  - 首查 `session_meta.payload` 获取线程标识、`cwd`、版本及 `source` / `thread_source` / 父线程线索（`source=exec` 仅表启动方式，不单凭它断言定时任务）。
  - 区分 `response_item`、`event_msg`、`turn_context`、`compacted`：同一用户消息或工具调用可能跨记录类型重复出现，按事件/轮次与 `call_id` 去重；`role=user` 可能为注入上下文，须结合结构确认真人输入；用量/计费记录不直接累加为实付指标。**精确游标键**：`(filePath, session_id, last_item_or_call_id, line_number)`。
- **Claude Code**：
  - 核对 `type=user/assistant/system`、嵌套 `message.role/content`、会话标识与消息 `uuid`；相同 `uuid` 的多行快照去重不重复计数。
  - `type=user` 常包裹 `tool_result`、系统注入或压缩摘要，必须检查内容块类型剥离工具返回，绝不因外层 `user` 角色误判为用户偏好或批准；子代理记录位于 `subagents/agent-*.jsonl`（结合 `isSidechain` 与父会话派发调用关联去重）。**精确游标键**：`(filePath, sessionId, last_message_uuid, line_number)`。
