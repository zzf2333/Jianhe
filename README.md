# Jianhe（渐合）

**以人为唯一主体的 AI 工作核心编译器——沉淀跨工具不变的内在核心，将各类 Agent 编译为可替换的分层外骨骼。**

简体中文 · **[English](./README.en.md)**

[![Release](https://img.shields.io/badge/release-v0.0.6%20(Pre--release)-0969da)](https://github.com/zzf2333/Jianhe/releases/tag/v0.0.6)
[![License: MIT](https://img.shields.io/badge/license-MIT-2da44e)](./LICENSE)
[![Runtime](https://img.shields.io/badge/runtime-Zero%20(Pure%20Skill)-8250df)](./skill/jianhe/SKILL.md)
[![Hosts](https://img.shields.io/badge/hosts-Claude%20Code%20%7C%20Codex%20%7C%20Antigravity%20(agy)%20%7C%20Pi-57606a)](./skill/jianhe/references/hosts.md)

[一键安装](#1-安装与升级) · [下载安装包](https://github.com/zzf2333/Jianhe/releases/download/v0.0.6/jianhe-v0.0.6.zip) · [Release 与校验值](https://github.com/zzf2333/Jianhe/releases/tag/v0.0.6) · [问题反馈](https://github.com/zzf2333/Jianhe/issues) · [社区讨论](https://github.com/zzf2333/Jianhe/discussions)

---

## 立意：为什么需要 Jianhe？

AI 编程宿主与底层模型迭代极快。围绕单一工具堆砌复杂的分组、胶水脚本和补丁提示词，往往在换工具或模型升级后迅速沦为注意力负担；而只盯着报错日志修修补补，又极易把因工具缺口被迫养成的人工绕行当成“个人习惯”写进常驻指令，让 `CLAUDE.md` / `AGENTS.md` / `GEMINI.md` 越积越厚、模型遵循度越用越低。

**渐合（Jianhe）** 的第一性出发点很直接：**模型与 Agent 都会过时，只有你自己的工作核心值得长期复利。**

| 常见困境（围绕单一工具攒规则） | Jianhe 的解法（围绕人的核心做分层编译） |
| --- | --- |
| 换宿主或升模型后，旧配置水土不服、从头折腾 | 唯一权威 `.jianhe/CORE.md` 与宿主解耦，按新宿主能力一键重投影外骨骼 |
| 常驻规则越写越长，稀释注意力甚至触发 `24 KB` 硬截断 | **L0 Hook → L1 按需 Skill → L2 常驻规则（默认 `≤12 KB`）** 刚度优先编译与存量代谢 |
| 工具缺陷逼出的手贴 `diff`、搬运上下文被固化成永久指令 | 单独剥离为 **`A<n>` 工具迁就靶子**，随宿主升级优先归零，绝不入核 |
| 规则只增不减，没人知道哪条还在起作用、删哪条会坏事 | **双轨有界代谢**：效率实验（`≤5`）到期无证默认剪枝 + `git merge-file` 保留手改安全撤回 |

---

## 设计思考

- **内核与分层外骨骼分离（L0 → L3 刚度编译）**：由你本人拥有、显式可读的 `.jianhe/CORE.md` 作为跨工具唯一中间表示（IR），只记经你确认的可证伪工作要求，禁做黑盒心理揣测。向下投影遵循**刚度优先律**——确定性禁令优先投射为 **L0 执行层硬门禁**（Hooks/权限，零上下文税），多步领域流程优先封装为 **L1 渐进披露 Skill**，仅全局价值取舍留在 **L2 常驻规则**；跨异构宿主共享源与单宿主局部参数物理隔离，防止裸软链单端手改瞬间污染全部宿主。
- **剥离“工具迁就”（`A<n>`）**：因上下文易断或接口缺失被迫重复的人工胶水，被隔离在待消除清单 `A<n>` 中作为靶子消除，绝不伪装成“个人偏好”永久固化。
- **双轨有界代谢，严防“毕业坟场”**：严格区分**效率实验（`Efficiency Hypothesis`）**与受限**边界公理（`Boundary Axiom`）**——效率实验受 `在验证 ≤5` 约束，到期有观察机会却无正向证据默认提议剪枝；高后果不可逆安全红线归入边界公理按事件核验“零违规且零误拦”，避免因日历 `N=0`（如两个月未碰生产库）被机械误杀。同时为 L2 常驻规则层设立**累计存量健康预算（默认 `≤12 KB` 且 `<80%` 宿主硬上限，如 `agy` `24 KB` 截断上限）**，超预算时必须先将旧条升级 L0、下沉 L1 或合并瘦身。
- **单一入口纯 Skill，日常零开销**：收敛为**唯一入口 `skill/jianhe/`**，无需预先判断该调“复盘”“改进”还是“维护”，同次对话内按需渐进加载子模式并无缝串联。**日常项目开发完全不读写 `.jianhe/`**；工作中途可用 10 秒快记分支或可选单行 `[Jianhe 待落盘]` 会话线索低摩擦留存想法。
- **人在回路，`git merge-file` 确定性可逆**：讨论不等于授权修改。写入前核现场、记录本人批准原话并保存 `before / after` 双快照；撤回旧方案时优先通过无副作用 `git merge-file -p <current> <after> <before>` 精确剥离原项并 100% 保留你后来的其他手改（遇同片段/邻接块冲突立即暂停对照，绝不整份覆盖）；严格分开报告“文件已写”“宿主已加载”与“真实体验改善”。

### 架构闭环与内部四路路由

对外只需与唯一的 [`jianhe`](./skill/jianhe/SKILL.md) 对话，内部按现场状态渐进加载子规程：

| 内部路由分支 | 何时自动启用 | 为你完成什么 |
| --- | --- | --- |
| **快记直通**（内置于 [`SKILL.md`](./skill/jianhe/SKILL.md)） | 日常开发间隙顺手说“把刚才这条要求/痛点记入候选，继续干活” | 10 秒走完写前备份门禁，记入 `CORE.md` 待确认区或 `A<n>` 清单并立即交还控制权 |
| **发现与破冰**（[`modes/discover.md`](./skill/jianhe/modes/discover.md)） | 首次接管存量配置（Day 0 反向破冰）、阶段复盘、排查返工或跨宿主漂移 | 从存量规则、纠偏信号与仓库紧邻手改 `diff` 提纯 `C<n>` 候选、剥离 `A<n>` 迁就、检出 5 类漂移 |
| **定锚与编译**（[`modes/project.md`](./skill/jianhe/modes/project.md)） | 评估外部方法/工具、跨宿主同步核心，或将复盘机会落地 | 核查 WIP 与 L2 存量双门禁，按 **L0 Hook → L1 Skill → L2 Rule** 编译投影并双快照备份落地 |
| **验证与收敛**（[`modes/converge.md`](./skill/jianhe/modes/converge.md)） | 方案到期检验、换模型/换宿主（如切入 `agy`）、清理积压规则 | 双轨结算 `Hypothesis` 与 `Axiom`，`git merge-file` 安全撤回无证项，反向吸收宿主手改并输出元自评 |

```mermaid
flowchart LR
    W["真实工作：意图 · 纠偏 · 紧邻 diff"] --> J["唯一入口 jianhe（Day 0 破冰 · 复盘 · 快记）"]
    J -->|"本人确认措辞"| C["CORE.md：用户内在核心（唯一权威 IR）"]
    C -->|"刚度优先编译 + 双重容量门禁"| P["分层外骨骼（L0 Hooks / L1 Skills / L2 Rules ≤12KB）"]
    P -->|"Claude Code · Codex · agy · Pi（日常零 .jianhe 读写）"| W
    P -->|"双轨到期收敛 / 现场手改"| M["converge：毕业留存 · git 三方撤回 · 反向吸收"]
    M -->|"更新核心 / 释放预算"| C
```

---

## 使用说明

### 1. 安装与升级

**方式一：命令行一键安装 / 升级（macOS / Linux）**

将下方 `TARGET_DIR` 改为你所用宿主的技能目录后执行（自动清理 `v0.0.5` 及更早版本的旧三目录并安装 `jianhe`）：

```bash
TARGET_DIR="$HOME/.agents/skills" && tmp="$(mktemp -d)" && \
  curl -fsSL https://github.com/zzf2333/Jianhe/releases/download/v0.0.6/jianhe-v0.0.6.zip -o "$tmp/jianhe.zip" && \
  unzip -q "$tmp/jianhe.zip" -d "$tmp" && mkdir -p "$TARGET_DIR" && \
  rm -rf "$TARGET_DIR/jianhe" "$TARGET_DIR/jianhe-review" "$TARGET_DIR/jianhe-improve" "$TARGET_DIR/jianhe-maintain" && \
  cp -R "$tmp/jianhe-v0.0.6/skill/jianhe" "$TARGET_DIR/jianhe" && rm -rf "$tmp"
```

**方式二：手动下载解压（macOS / Linux / Windows）**

1. 下载并解压 [`jianhe-v0.0.6.zip`](https://github.com/zzf2333/Jianhe/releases/download/v0.0.6/jianhe-v0.0.6.zip)（可对照 Release 页 `SHA256SUMS` 校验）。
2. 将包内 `skill/jianhe` **完整目录**复制到下方对应宿主技能目录，重载宿主或新开会话即可直接对话。

| 宿主 | 用户级 Skill 目录 / 声明挂载方式（Windows 将 `~` 对应为 `%USERPROFILE%`） |
| --- | --- |
| **Antigravity (`agy`)** | `~/.gemini/config/skills/jianhe/`、`~/.gemini/antigravity-cli/skills/jianhe/` 或兼容目录 `~/.agents/skills/jianhe/`；亦可在 `~/.gemini/config/skills.json` 的 `entries` 中填入包含 `jianhe` 的**父目录绝对路径**免复制挂载 |
| **Claude Code** | `~/.claude/skills/jianhe/` |
| **Codex** | `~/.agents/skills/jianhe/` |
| **Pi** | `~/.pi/agent/skills/jianhe/` |

> [!IMPORTANT]
> **旧版升级提示**：请务必整目录复制 `skill/jianhe/`，并清理各宿主技能目录（含 `~/.agents/skills/` 或 `skills.json`）下旧的 `jianhe-review`、`jianhe-improve`、`jianhe-maintain` 三个目录。`v0.0.4/v0.0.5` 既有 `~/.jianhe/` 数据原样兼容（若全局指令已安装旧版协同轻约定，可在维护时获批同步为单入口版）；`v0.0.3` 旧目录保留全部历史并在维护时分批分诊补建 `CORE.md`。

### 2. 直接用自然语言开始（30 秒上手）

无需初始化命令、无需预填配置表、无需记忆内部阶段名：

- **Day 0 存量破冰提纯（最推荐首次体验）**：`第一次用 jianhe。请扫描我现在各工具的全局指令和当前项目近期提交，帮我提纯真正属于我的 CORE.md 候选，挑出过时补丁、工具迁就和跨工具冲突，先只给诊断不改文件。`
- **工作中途 10 秒快记**：`用 jianhe 快记一条候选：以后跨模块改动一律先跑真实入口 E2E，不写锁死实现形状的 mock 单测；记入待确认区就行，不展开分析。`
- **定期复盘与查漂移**：`用 jianhe 复盘上次到现在的使用：看我在哪些环节反复纠偏或紧邻手改返工、各宿主配置有没有漂移或超预算，先给分析结论。`
- **评估外部做法与跨宿主投影**：`用 jianhe 评估这套做法适不适合我的核心，优先看能不能做成 agy/Claude 的 Hook 或按需 Skill 而不塞进常驻 AGENTS.md，讲清代价与退出办法。`
- **到期剪枝与换宿主对齐**：`我刚把主力工具切到 agy，用 jianhe 检查之前的优化项哪些该毕业、哪些没证据该撤回，并规划好新宿主的分层投影。`

### 3. 本地数据目录（按需创建，不进项目仓库）

默认位于 `~/.jianhe/`，仅在调用 `jianhe` 时按需读写，绝不集中复制任何凭证值：

```text
.jianhe/
├── CORE.md            # 用户内在核心（已确认四节 / 待确认候选 / A<n> 工具迁就靶子）
├── README.md          # 全局导航与双轨看板（在验证 ≤5 / 待决定 ≤5 / 生效公理 / L2 字节水位 / 下次复盘日）
├── assets/<维护项>/   # L0-L3 跨宿主投影说明、通用内容源或原位登记（含层级溯源映射表）
└── logs/<任务目录>/   # 任务 log.md（证据、决策、批准原话、复合游标）与双快照 backups/{before,after}
```

深入机制细则见随包规范：[`contract.md`](./skill/jianhe/references/contract.md)（四层契约、`CORE.md` 六约束、L0–L3 刚度分层、`Axiom/Hypothesis` 双轨看板与 L2 预算、`git merge-file` 三方恢复与投影轻约定）、[`signal-reading.md`](./skill/jianhe/references/signal-reading.md)（三级信号优先级、`rg -F` 锚点索引、增量游标与运行隔离）与 [`hosts.md`](./skill/jianhe/references/hosts.md)（Antigravity `agy` / Claude Code / Codex / Pi 四宿主投影预算与轨迹去重矩阵）。

---

## 验证状态与边界

当前版本为 **Pre-release（`v0.0.6`）**，不附带代码测试框架，如实区分已完成核验与未验证边界：

- **结构与一致性核验**：`VERSION` 与 `skill/jianhe/SKILL.md` 元数据一致，`skill/jianhe/` 单目录 7 份文档及顶层中英文文档全部本地相对链接可达且零跨目录外部依赖，主入口 `SKILL.md`（53 行）保持高信噪比渐进披露。
- **隔离沙箱演练证据**：
  - `v0.0.3` 基础机制合成走查：验证跨来源去重续接、轨迹身份关联与权限边界、五类指标限制（`0/0` 禁写 `0%`、环境变化不可比等）及写前备份与三方恢复。
  - `v0.0.4` 三场景单目录沙箱演练：实测两次纠偏提炼候选不擅建 `CORE.md`、手贴 `diff` 隔离为迁就 `A1`、拦截被当场否决线索、双端漂移检出、旧版待办分诊、`5/5` 满额阻塞新增复杂度并放行纯删减、无证项三方撤回保留后续手改、手改反向吸收及元自评。
  - `v0.0.6` 单入口核心编译器与 `agy` 四场景隔离沙箱演练：在仅挂载单一 `skill/jianhe/` 的新鲜子代理上下文中，实测验证了**渐进按需加载**（`discover`、快记直通、`converge→project` 分别仅加载对应子文件）、**Day 0 存量反向破冰与 `agy` 双轨轨迹读取**（仅对 `transcript.jsonl` 截断行单行回查 `transcript_full.jsonl`，剥离 `<ADDITIONAL_METADATA>` 等外层标签，拦截子代理 `invoke_subagent` 委派提示与空话，检出 `25.9 KB` 超预算触发 `agy` `24,000 bytes` 截断及跨宿主裸软链 inode 联动风险且不擅建 `CORE.md` / 不擅拆软链）、**10 秒快记直通首次新建 `CORE.md`**（零加载 `modes/*.md`，记录最大编号与 `.before.absent / after` 快照）、**同会话跨模式串联 `converge → project` 与双轨代谢**（60 天 `N=0` 的 `Boundary Axiom` 免于日历强退，`WIP=5` 满额下合法放行第 4 节红线投射为 `agy` `.agents/hooks.json` `PreToolUse` L0 硬拦截并经 9 组 `stdin→stdout` 用例校验），以及 **`git merge-file -p` 确定性三方恢复双分支**（异节手改退出码 `=0` 精准剥离原项并保留后续手改，同片段/紧邻块手改冲突退出码 `=1` 当场暂停零覆盖保护）。
- **尚未验证的真实边界**：跨四宿主（`agy` CLI/2.0/IDE 三端、Claude Code、Codex、Pi）日常对话原生自动触发对比、Windows 实机路径与 PowerShell 行为，以及跨多月真实迭代下 L2 `12 KB` 存量预算与双轨代谢的长期体感收敛曲线。
- **参与和反馈**：欢迎在 [Issues](https://github.com/zzf2333/Jianhe/issues) 报告缺陷（建议附上 `v0.0.6`、宿主版本与脱敏 `log.md` 片段，勿含私钥或私人源码），或在 [Discussions](https://github.com/zzf2333/Jianhe/discussions) 交流跨宿主 `CORE.md` 与 L0 Hook 实践。

---

## 许可证

[MIT](./LICENSE)
