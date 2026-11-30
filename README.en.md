# Jianhe (渐合)

**A Human-Centric Engineering Core Compiler for Coding Agents — Distill your durable User Core once, and compile replaceable exoskeletons across Claude Code, Codex, Google Antigravity (`agy`), and Pi.**

[简体中文](./README.md) · **English**

[![Release](https://img.shields.io/badge/release-v0.0.6%20(Pre--release)-0969da)](https://github.com/zzf2333/Jianhe/releases/tag/v0.0.6)
[![License: MIT](https://img.shields.io/badge/license-MIT-2da44e)](./LICENSE)
[![Runtime](https://img.shields.io/badge/runtime-Zero%20(Pure%20Skill)-8250df)](./skill/jianhe/SKILL.md)
[![Hosts](https://img.shields.io/badge/hosts-Claude%20Code%20%7C%20Codex%20%7C%20Antigravity%20(agy)%20%7C%20Pi-57606a)](./skill/jianhe/references/hosts.md)

[Quick Install](#1-install--upgrade) · [Download ZIP](https://github.com/zzf2333/Jianhe/releases/download/v0.0.6/jianhe-v0.0.6.zip) · [Release & Checksums](https://github.com/zzf2333/Jianhe/releases/tag/v0.0.6) · [Issues](https://github.com/zzf2333/Jianhe/issues) · [Discussions](https://github.com/zzf2333/Jianhe/discussions)

---

## Why Jianhe?

Coding agents and frontier models churn every few weeks. Tweaking ad-hoc prompt patches around one tool leads to two traps: switching harnesses forces a painful rebuild, while reactive patches turn temporary tool workarounds (like manually pasting `git diff` across subagents) into permanent bloat inside `CLAUDE.md`, `AGENTS.md`, or `GEMINI.md` — diluting model attention and silently hitting hard byte caps (such as Antigravity's `24,000-byte` truncation limit).

**Jianhe** starts from a first-principles premise: **Models and agents expire; only your own engineering core compounds.**

| Ad-Hoc Harness Tweaking | Jianhe Core Compiler |
| --- | --- |
| Rebuilding configs from scratch whenever you switch agents or upgrade models | Keep one user-owned `.jianhe/CORE.md` (IR) and re-project across hosts on demand |
| Ever-growing `AGENTS.md` / `CLAUDE.md` diluting instruction following or getting truncated | **Rigidity-first compilation**: **L0 Hooks → L1 Progressive Skills → L2 Always-on Rules (`≤12 KB` cap)** |
| Manual glue workarounds solidified into permanent prompt instructions | Isolated as **`A<n>` Tool Accommodations** targeted for elimination as hosts evolve |
| Append-only rule graveyards with no exit criteria or safe rollback | **Dual-track bounded RSI**: `≤5` active hypotheses pruned by default + `git merge-file` 3-way revert |

---

## Core Design Principles

- **Separate User Core from Replaceable Exoskeletons (`L0 → L3`)**: `.jianhe/CORE.md` stores only explicit, falsifiable engineering priorities, quality bars, domain workflows, and trust boundaries confirmed in your own words — zero black-box psychological guessing. Projections follow a strict **rigidity gradient**: deterministic red lines compile to **L0 execution gates** (`PreToolUse`/`Stop` hooks, sandbox permissions — zero context tax); multi-step procedures compile to **L1 progressive skills**; only global trade-offs stay in **L2 always-on rules**, physically isolating host-specific syntax from shared cross-host sources.
- **Strip Out Tool Accommodations (`A<n>`)**: Repetitive human glue forced by current context or tool gaps is quarantined in `A<n>` as debt to retire — never fossilized as "user preference".
- **Dual-Track Bounded Metabolism (No Rule Graveyards)**: Jianhe separates **`Efficiency Hypotheses`** (`WIP ≤ 5`, expiring after 30 days or 3 relevant tasks and proposed for pruning when lacking real positive evidence) from strictly scoped **`Boundary Axioms`** (high-consequence safety/auth red lines verified by `0 violations & 0 false blocks`, protected against naive `N=0` calendar deletion). Simultaneously, **L2 always-on rules enforce a cumulative `≤12 KB` budget** (`<80%` of host hard caps), requiring L0/L1 offloading or pruning before new L2 entries land.
- **Single-Entrypoint Pure Skill, Zero Daily Overhead**: Delivered as one self-contained directory (`skill/jianhe/`) — no CLI binary, no daemon, no database. **Normal coding sessions never read or write `.jianhe/`.** Inside Jianhe, progressive sub-modes (`discover`, `project`, `converge`, plus a 10-second fast-capture branch) load on demand and chain seamlessly in one session.
- **Human-in-the-Loop & Deterministic 3-Way Revert**: Discussion never implies write permission. Every approved change records `before / after` snapshots; reverting an expired experiment runs side-effect-free `git merge-file -p <current> <after> <before>` to strip only the original change while **preserving 100% of your subsequent manual edits** (pausing safely on overlapping hunks). File writes, host reload status, and real workflow improvement are reported strictly separately.

```mermaid
flowchart LR
    W["Real Work: Intent · Corrections · Immediate Diffs"] --> J["Single Skill: jianhe (Bootstrap · Review · Fast Capture)"]
    J -->|"Confirmed wording"| C["CORE.md: User Core (Authoritative IR)"]
    C -->|"Rigidity-first compile + WIP & L2 gates"| P["Exoskeletons (L0 Hooks / L1 Skills / L2 Rules ≤12KB)"]
    P -->|"Claude Code · Codex · agy · Pi (Zero daily .jianhe I/O)"| W
    P -->|"Dual-track convergence / Manual edits"| M["converge: Graduate · git 3-way revert · Reverse-absorb"]
    M -->|"Evolve Core / Reclaim budget"| C
```

---

## Quick Start

### 1. Install & Upgrade

**Option A: One-Line Install / Upgrade (macOS / Linux)**

Set `TARGET_DIR` to your host's skill directory and run (automatically cleans up legacy `v0.0.5` `jianhe-*` directories):

```bash
TARGET_DIR="$HOME/.agents/skills" && tmp="$(mktemp -d)" && \
  curl -fsSL https://github.com/zzf2333/Jianhe/releases/download/v0.0.6/jianhe-v0.0.6.zip -o "$tmp/jianhe.zip" && \
  unzip -q "$tmp/jianhe.zip" -d "$tmp" && mkdir -p "$TARGET_DIR" && \
  rm -rf "$TARGET_DIR/jianhe" "$TARGET_DIR/jianhe-review" "$TARGET_DIR/jianhe-improve" "$TARGET_DIR/jianhe-maintain" && \
  cp -R "$tmp/jianhe-v0.0.6/skill/jianhe" "$TARGET_DIR/jianhe" && rm -rf "$tmp"
```

**Option B: Manual Archive Install (macOS / Linux / Windows)**

1. Download [`jianhe-v0.0.6.zip`](https://github.com/zzf2333/Jianhe/releases/download/v0.0.6/jianhe-v0.0.6.zip) and verify against `SHA256SUMS`.
2. Copy the complete `skill/jianhe` directory (keeping `modes/` and `references/` intact) into your host's skill folder and start a new session:

| Host | User-Level Skill Location (Map `~` to `%USERPROFILE%` on native Windows) |
| --- | --- |
| **Antigravity (`agy`)** | `~/.gemini/config/skills/jianhe/`, `~/.gemini/antigravity-cli/skills/jianhe/`, or `~/.agents/skills/jianhe/`; or mount zero-copy via `entries` (absolute parent path) in `~/.gemini/config/skills.json` |
| **Claude Code** | `~/.claude/skills/jianhe/` |
| **Codex** | `~/.agents/skills/jianhe/` |
| **Pi** | `~/.pi/agent/skills/jianhe/` |

> [!IMPORTANT]
> **Upgrading from `v0.0.5` or earlier**: Remove the three legacy folders (`jianhe-review`, `jianhe-improve`, `jianhe-maintain`) from all skill directories / `skills.json` before placing `jianhe/`. Existing `~/.jianhe/` data from `v0.0.4/v0.0.5` works out of the box without migration; `v0.0.3` items remain preserved for batched triage.

### 2. Talk to `jianhe` in Plain Language

No init commands or config forms required — Note that bundled skill specifications are currently authored in Chinese while cross-language interaction follows your prompt and host rules:

- **Day 0 Reverse Bootstrap (Best first run)**: `"First time using jianhe. Scan my current global agent instructions and recent commits in this repo: extract real CORE.md candidates, flag outdated model patches, tool accommodations, and cross-host conflicts. Diagnosis only — don't edit files yet."`
- **10-Second Fast Capture**: `"Use jianhe to quick-capture a candidate: always verify cross-module changes via real E2E entrypoints rather than implementation-locking mocks. Save to pending candidates only so I can keep coding."`
- **Periodic Drift & Signal Review**: `"Use jianhe to review my recent sessions since last check: where did I repeatedly interrupt or hand-patch commits right after the agent, and have my host configs drifted or exceeded the L2 budget?"`
- **Evaluate & Compile New Workflows**: `"Use jianhe to evaluate whether this workflow fits my CORE.md. Prefer compiling deterministic checks into an agy/Claude PreToolUse hook or on-demand skill instead of bloating AGENTS.md."`
- **Converge & Prune**: `"I just switched my primary CLI to agy. Use jianhe to audit my active experiments, revert expired ones with zero evidence, and align my exoskeleton for agy."`

### 3. On-Demand User Directory (`~/.jianhe/`)

Created lazily only when invoking `jianhe`, kept outside project repos, and never used to copy secret values:

```text
.jianhe/
├── CORE.md            # Authoritative User Core (4 confirmed sections / pending candidates / A<n> accommodations)
├── README.md          # Bounded RSI board (Validating ≤5 / Pending ≤5 / Active Axioms / L2 byte level)
├── assets/<item>/     # L0-L3 projection docs, host-agnostic sources & traceability tables
└── logs/<task>/       # Two-layer log.md (evidence, exact approvals, cursors) & backups/{before,after}
```

---

## Verification Status & Known Boundaries

Current status: **Pre-release (`v0.0.6`)**, pure Markdown skill package with no code test runner:

- **Verified**: Version parity (`0.0.6`), 100% reachable relative links and single-folder self-containment across `skill/jianhe/` and root docs, two rounds of independent fresh-context specification review (`P0=0, P1=0`), and four isolated out-of-repo sandbox E2E runs (`S1` Day 0 reverse bootstrap + `agy` dual-track `transcript.jsonl` single-line lookup + `24 KB` truncation & bare-symlink hazard detection; `S2` `converge → project` chaining + `N=0` `Boundary Axiom` preservation + `agy` `.agents/hooks.json` `PreToolUse` blocking + `git merge-file` `exit=1` conflict pause; `S3a` 10-second fast capture creating `CORE.md` without loading `modes/*`; `S3b` `git merge-file` `exit=0` surgical revert preserving subsequent user edits).
- **Not Yet Verified in Production**: Native auto-discovery comparison across all three Antigravity surfaces (`agy` CLI / 2.0 / IDE) alongside Claude Code, Codex, and Pi; native Windows PowerShell path edge cases; and multi-month real-world convergence curves under the `12 KB` L2 budget.
- **Feedback**: Open an [Issue](https://github.com/zzf2333/Jianhe/issues) (include `v0.0.6`, host version, and redacted `log.md` excerpts — never attach tokens or private code) or join [Discussions](https://github.com/zzf2333/Jianhe/discussions).

---

## License

[MIT](./LICENSE)
