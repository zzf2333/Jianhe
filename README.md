# Jianhe（渐合）

**让 AI 渐次贴合你的工作方式，而不是让你去迁就工具。**

简体中文 · [English](./README.en.md) · `v0.0.7` Pre-release · [下载安装包](https://github.com/zzf2333/Jianhe/releases/download/v0.0.7/jianhe-v0.0.7.zip) · [问题反馈](https://github.com/zzf2333/Jianhe/issues) · [交流讨论](https://github.com/zzf2333/Jianhe/discussions)

---

## 立意

今天用 AI 写代码，最消耗精力的往往不是任务本身，而是反复调教工具。

每换一个趁手的 Agent（Claude Code、Codex、Antigravity、Pi），或者底层模型升一次级，之前费心攒下的提示词、角色分工和防呆补丁就有一大半水土不服。更隐蔽的麻烦是配置会不知不觉变厚：遇到一次失误就补一条禁令，遇到上下文断层就习惯手动贴一遍 `diff`，再把这些权宜之计写进全局规则。时间一长，`CLAUDE.md` 或 `AGENTS.md` 变成几百行没人敢动的补丁堆，模型越读越分心，真正重要的工程标准反而被淹没了。

**渐合（Jianhe）** 只围绕一个朴素的判断展开：**模型与工具都会过时，只有你自己的工作核心值得长期复利。**

你在意什么样的交付结果、坚持怎样的代码品味与验收门槛、习惯如何拆解复杂问题、哪些高风险动作绝不允许越界——这些属于“人”的准则本不该绑死在某一款软件上。Jianhe 帮你把这套内在核心单独沉淀下来，让各类 Agent 回归它们本来的位置：随时可以替换、随能力演进而调整的执行外骨骼。

---

## 设计思考

- **把“你的核心”和“工具配置”分开**：你本人拥有、随时可读可改的 `.jianhe/CORE.md` 是唯一底稿。它只记录经你亲口确认、具体可检验的工作要求，不做心理揣测，也不收“写代码要严谨”之类的空话。各款工具里的配置文件只是它的下游投射；你在某个工具里顺手改出的好做法，维护时也能反向收拢回底稿。
- **别把“迁就工具”当成个人习惯**：很多重复动作（比如每次派子任务前手动搬运背景）只是因为当前工具能力有缺口。Jianhe 会把这类动作单独记入“待消除清单”，一旦工具升级或换了更合适的机制就优先砍掉，绝不写进长期规则里固化下来。
- **把规则放到打扰最小的地方**：不是每条要求都该塞进常驻提示词里占上下文。能靠工具钩子（Hook）或权限直接拦住的红线，就交给执行层硬性把关；特定场景才用得上的多步流程，就收进按需读取的 Skill；常驻规则始终控制篇幅，只留真正跨场景的价值取舍。
- **有进有退，不攒规则坟场**：看板默认最多同时验证 **5 项**改进尝试。每加一套新做法，都要说清“出现什么变化算真省事了”以及何时复盘；到期没带来实际改善就默认提议撤回，而低频但高后果的安全底线则独立守护，不会因为久未触发被机械删掉。
- **日常零打扰，撤回留手改**：Jianhe 本身只是一个纯文本 Skill，没有 CLI、没有后台服务，**平时写项目完全不读写 `.jianhe/` 目录**。只有在你主动发起复盘、评估新思路或清理旧规则时它才介入；每次修改配置前留存快照，撤回旧尝试时通过三方比对只剥离原改动，完整保留你后来自己改过的其他内容。

![Jianhe 渐合闭环示意图](./assets/jianhe-flow.svg)

---

## 开始使用

### 1. 安装

下载并解压 [`jianhe-v0.0.7.zip`](https://github.com/zzf2333/Jianhe/releases/download/v0.0.7/jianhe-v0.0.7.zip)，将里面的 **`skill/jianhe` 整个文件夹**放入你常用工具的技能目录，重开一次会话即可：

| 工具 | 技能放置位置（Windows 将 `~` 换为 `%USERPROFILE%`） |
| --- | --- |
| **Claude Code** | `~/.claude/skills/jianhe/` |
| **Codex** | `~/.agents/skills/jianhe/` |
| **Antigravity (`agy`)** | `~/.gemini/config/skills/jianhe/` 或 `~/.agents/skills/jianhe/`（也可在 `skills.json` 中指向父目录挂载） |
| **Pi** | `~/.pi/agent/skills/jianhe/` |

若在 macOS 或 Linux 终端，也可将下方 `TARGET_DIR` 改为对应目录直接安装或升级（会自动清理 `v0.0.5` 及更早版本的旧目录，`~/.jianhe/` 数据原样保留）：

```bash
TARGET_DIR="$HOME/.agents/skills" && tmp="$(mktemp -d)" && \
  curl -fsSL https://github.com/zzf2333/Jianhe/releases/download/v0.0.7/jianhe-v0.0.7.zip -o "$tmp/jianhe.zip" && \
  unzip -q "$tmp/jianhe.zip" -d "$tmp" && mkdir -p "$TARGET_DIR" && \
  rm -rf "$TARGET_DIR/jianhe" "$TARGET_DIR/jianhe-review" "$TARGET_DIR/jianhe-improve" "$TARGET_DIR/jianhe-maintain" && \
  cp -R "$tmp/jianhe-v0.0.7/skill/jianhe" "$TARGET_DIR/jianhe" && rm -rf "$tmp"
```

### 2. 直接用自然语言对话

不需要运行初始化命令，也不需要区分内部阶段，像平时和搭档讨论一样开口即可：

- **梳理现有配置（推荐第一次试）**
  > “第一次用 jianhe。帮我看看现在各工具里的全局规则和最近提交：哪些是真正属于我的核心要求，哪些是过时补丁或被迫迁就工具的手工活？先给我一份诊断，暂不改文件。”
- **干活中途顺手记一笔**
  > “用 jianhe 快记一条候选：跨模块改动一律跑真实入口验证，别写锁死内部实现的 mock 单测。先放待确认区，我继续写代码。”
- **阶段复盘与评估新做法**
  > “用 jianhe 复盘我最近在哪些地方反复打断或返工；顺便看看网上这套工作流适不适合我，能不能做成自动钩子或按需技能，别往常驻规则里硬塞。”
- **清理旧规则与换工具对齐**
  > “我最近把主力工具切到了 agy。用 jianhe 检查之前的尝试哪些真有用、哪些该撤回，再把我的核心习惯对齐到新环境。”

### 3. 本地数据长什么样

调用 `jianhe` 时，它会在你的主目录按需维护 `~/.jianhe/`（不进入代码仓库，也不复制任何密钥或 Token）：

```text
.jianhe/
├── CORE.md            # 你的工作核心（已确认准则 / 待确认候选 / 待消除的工具迁就）
├── README.md          # 全局看板（正在验证的尝试 ≤5 / 待决定想法 ≤5 / 下次复盘提醒）
├── assets/<名称>/     # 跨工具投射说明与溯源映射
└── logs/<日期任务>/   # 每次分析、批准原话与改前快照备份
```

如果你想了解底层约束与细节，可以翻阅随包附带的三份参考文档：[`contract.md`](./skill/jianhe/references/contract.md)（核心契约与安全恢复规则）、[`signal-reading.md`](./skill/jianhe/references/signal-reading.md)（信号识别与增量读取方法）与 [`hosts.md`](./skill/jianhe/references/hosts.md)（四款工具的配置与日志差异对照）。

---

## 当前状态与边界

本项目目前处于 **Pre-release（`v0.0.7`）** 阶段：

- **已验证的部分**：包内结构与本地链接完整性、两轮独立规范审查，以及多轮隔离沙箱演练——覆盖存量配置提纯、跨工具软链与规则超限截断诊断、`Antigravity` 双轨会话按需读取、钩子落地拦截，以及保留用户后续手改的 `git merge-file` 三方安全撤回与冲突暂停保护。
- **仍在持续打磨的部分**：跨四款工具在真实长周期日常开发中的原生触发体验对比、Windows 实机路径细节，以及数月尺度下规则代谢的实际体感。

使用中遇到任何别扭的地方，欢迎直接提 [Issue](https://github.com/zzf2333/Jianhe/issues) 或在 [Discussions](https://github.com/zzf2333/Jianhe/discussions) 聊聊你的做法（贴日志片段前请留意抹掉私人路径与敏感信息）。

---

## 许可证

[MIT](./LICENSE)
