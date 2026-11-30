# Jianhe (渐合)

**Let AI gradually fit the way you work — instead of bending your workflow around every new tool.**

[简体中文](./README.md) · English · `v0.0.7` Pre-release · [Download ZIP](https://github.com/zzf2333/Jianhe/releases/download/v0.0.7/jianhe-v0.0.7.zip) · [Issues](https://github.com/zzf2333/Jianhe/issues) · [Discussions](https://github.com/zzf2333/Jianhe/discussions)

---

## Why Jianhe

The hardest part of working with coding agents today is rarely the code itself — it is maintaining the harness around them.

Every time you try a new agent (Claude Code, Codex, Antigravity, Pi) or a frontier model shifts its behavior, half of your carefully tuned prompts, subagents, and guardrails stop fitting. Worse, instructions tend to grow in only one direction: a mistake happens, you add a warning; context drops between tasks, you form a habit of pasting `git diff` by hand and write that workaround into your global rules. Months later, `CLAUDE.md` or `AGENTS.md` turns into a fragile graveyard of patches nobody dares to delete, diluting the model's attention when it matters most.

**Jianhe** is built on a simple conviction: **Models and agents expire; only your own engineering core compounds.**

What outcomes you prioritize, where you set your quality bar, how you slice and verify work, and which actions must never cross trust boundaries — those belong to you, not to any single tool. Jianhe keeps that human core clean and durable, treating every agent harness as a replaceable exoskeleton.

---

## How It Thinks

- **One durable core, replaceable configs**: `.jianhe/CORE.md` is your single source of truth — plain, readable, and owned by you. It holds only concrete, testable working standards confirmed in your own words, never vague slogans ("write clean code") or black-box personality guesses. Agent configs become downstream projections, while good habits you improvise directly inside a host can be absorbed back into your core.
- **Don't mistake workarounds for preferences**: Repetitive glue steps forced by current tool limitations (like manually copying context across sessions) are quarantined on an "accommodations to eliminate" list — retired as soon as tools improve, never fossilized as permanent instructions.
- **Put rules where they cost the least attention**: Not everything belongs in an always-on prompt. Deterministic red lines belong in execution hooks or permissions where they cost zero context tokens; multi-step domain routines belong in on-demand skills; always-on rules stay lean and reserved for genuine cross-cutting trade-offs.
- **Bounded trials, default pruning**: Jianhe caps active workflow experiments at **5** by default. Every new rule or habit states what tangible relief it should bring and when to review it. Experiments that expire without real positive evidence are proposed for removal, while rare, high-stakes safety boundaries are guarded separately so quiet months never cause accidental deletion.
- **Zero daily overhead, safe rollback**: Jianhe is a pure Markdown skill — no CLI binary, no daemon, no database, and **zero reads or writes to `.jianhe/` during normal coding**. It steps in only when you ask to reflect, evaluate an idea, or clean house. Every approved edit snapshots before and after states, using three-way merge (`git merge-file`) on rollback so your later manual edits stay intact.

![How Jianhe fits around your workflow](./assets/jianhe-flow.en.svg)

---

## Getting Started

### 1. Install

Unzip [`jianhe-v0.0.7.zip`](https://github.com/zzf2333/Jianhe/releases/download/v0.0.7/jianhe-v0.0.7.zip), copy the **`skill/jianhe` folder** into your agent's skill directory, and start a fresh session:

| Agent | Skill Directory (Use `%USERPROFILE%` for `~` on native Windows) |
| --- | --- |
| **Claude Code** | `~/.claude/skills/jianhe/` |
| **Codex** | `~/.agents/skills/jianhe/` |
| **Antigravity (`agy`)** | `~/.gemini/config/skills/jianhe/` or `~/.agents/skills/jianhe/` (or point `skills.json` at its parent folder) |
| **Pi** | `~/.pi/agent/skills/jianhe/` |

On macOS or Linux, you can also set `TARGET_DIR` to the folder above and install or upgrade in one step (cleans up legacy `v0.0.5` `jianhe-*` folders while keeping `~/.jianhe/` intact):

```bash
TARGET_DIR="$HOME/.agents/skills" && tmp="$(mktemp -d)" && \
  curl -fsSL https://github.com/zzf2333/Jianhe/releases/download/v0.0.7/jianhe-v0.0.7.zip -o "$tmp/jianhe.zip" && \
  unzip -q "$tmp/jianhe.zip" -d "$tmp" && mkdir -p "$TARGET_DIR" && \
  rm -rf "$TARGET_DIR/jianhe" "$TARGET_DIR/jianhe-review" "$TARGET_DIR/jianhe-improve" "$TARGET_DIR/jianhe-maintain" && \
  cp -R "$tmp/jianhe-v0.0.7/skill/jianhe" "$TARGET_DIR/jianhe" && rm -rf "$tmp"
```

### 2. Start a Conversation

No setup commands or forms needed — just talk to `jianhe` in plain language (bundled reference files are authored in Chinese, while conversation follows your language):

- **Distill your existing setup (great first run)**
  > "First time using jianhe. Look through my current global instructions across agents and recent commits here: separate my real working standards from outdated model patches and manual workarounds. Give me a diagnosis first without editing files."
- **Quick-save a rule mid-task**
  > "Use jianhe to save a candidate: verify cross-module changes through real entrypoints instead of implementation-locking mocks. Drop it into pending candidates so I can get back to work."
- **Reflect & evaluate a new idea**
  > "Use jianhe to check where I kept interrupting or hand-fixing commits lately — and see if this new workflow fits me, ideally as a hook or on-demand skill rather than extra always-on prompt text."
- **Prune old rules or switch agents**
  > "I just moved my daily work to agy. Use jianhe to check which of my past experiments actually helped, revert the dead weight, and align my core setup for agy."

### 3. What Lives in `~/.jianhe/`

Created on demand in your home directory, kept outside project repositories, and never used to copy credentials:

```text
.jianhe/
├── CORE.md            # Your working core (confirmed standards / pending candidates / tool workarounds)
├── README.md          # Active board (up to 5 active trials / up to 5 pending ideas / next review date)
├── assets/<name>/     # Cross-agent projection notes and traceability map
└── logs/<task>/       # Session evidence, exact approvals, and before/after snapshots
```

For full mechanics, see the bundled references: [`contract.md`](./skill/jianhe/references/contract.md), [`signal-reading.md`](./skill/jianhe/references/signal-reading.md), and [`hosts.md`](./skill/jianhe/references/hosts.md).

---

## Status & Known Boundaries

Jianhe is currently in **Pre-release (`v0.0.7`)**:

- **What has been verified**: Archive integrity and relative link checks, two rounds of independent specification review, and isolated sandbox walkthroughs covering legacy config distillation, cross-agent symlink and rule-truncation detection, `Antigravity` dual-track transcript reading, hook enforcement, and `git merge-file` rollbacks that preserve subsequent manual edits while pausing safely on conflicts.
- **What remains to be proven in the wild**: Long-horizon day-to-day auto-invocation across all four agents, native Windows path edge cases, and multi-month convergence feel over sustained real projects.

Questions, rough edges, or workflow stories are welcome in [Issues](https://github.com/zzf2333/Jianhe/issues) and [Discussions](https://github.com/zzf2333/Jianhe/discussions) (please strip private paths and secrets before sharing log excerpts).

---

## License

[MIT](./LICENSE)
