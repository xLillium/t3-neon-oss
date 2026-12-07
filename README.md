<div align="center">

# `t3-neon-oss`

**PR-native SotA OSS multi-model orchestration skill for Gemini 4 Neon in [T3 Code](https://github.com/pingdotgg/t3code).**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](./LICENSE)
[![Platform: T3 Code](https://img.shields.io/badge/platform-T3%20Code-111111?style=flat-square)](https://github.com/pingdotgg/t3code)
[![Orchestrator: Gemini 4 Neon](https://img.shields.io/badge/orchestrator-Gemini%204%20Neon-4285F4?style=flat-square)](#model-roster--fallback-chains)
[![Trigger: Manual Only](https://img.shields.io/badge/trigger-%24t3--neon--oss%20(manual)-2ea44f?style=flat-square)](#usage)

[Installation](#installation) · [Architecture](#architecture) · [Routing Matrix](#routing-matrix) · [Usage](#usage) · [vs. `t3-neon-ulw`](#t3-neon-oss-vs-t3-neon-ulw) · [Repository Layout](#repository-layout)

</div>

---

`t3-neon-oss` is a manual-only agent skill that turns a **Gemini 4 Neon** main thread inside [T3 Code](https://github.com/pingdotgg/t3code) into a **GitHub PR-native open-source engineering orchestrator** across **Antigravity** (Neon / Carbon / Hydrogen), **Codex** (Astra / Sol), **Claude Code** (Opus 5.5 / Sonnet 5.5 / Fable 5.2), and optional **Pi / OmO** lanes.

Instead of accumulating unreviewed commits directly on `main`, every change moves through an **isolated feature worktree → Contract-First parallel fan-out → early Draft PR with Proof-of-Work receipts → blind cross-family review posted onto GitHub → event-driven CI self-healing → SHA-pinned squash auto-merge** (or kept open when you ask).

## Highlights

- **Manual-Only Activation** — Never self-triggers in the background. Loads strictly when you type `$t3-neon-oss` or `/t3-neon-oss`.
- **Zero Direct Commits to `main`/`master`** — Mandatory `t3_worktree_status` + safe `t3_worktree_handoff` preflight ensures every change lives on a clean Conventional-Commit feature branch inside an isolated worktree.
- **Full GitHub Visibility Away From T3** — Opens a **Draft PR early** (`pull_request_create(draft: true)`) with a living Scenario Contract checklist, `<details>` Proof-of-Work receipts, and **Cross-Family Blind Review Audit Comments** posted directly on the PR (`pull_request_respond`).
- **Contract-First Parallel Worktrees & Zero Leaked Branches** — Locks shared interfaces/types read-only before fanning out `isolation: "worktree"` writers; runs read-only recon scouts and blind reviewers strictly on `isolation: "shared"` so `t3/review-*` branches never pile up.
- **Event-Driven CI Self-Healing (Hard Cap: 3)** — Uses T3 Code's native `watch_pull_request`, `ci_logs(tailLines: 200)`, and `ci_rerun` with immediate-state checking (`checksState: "passing"`) and strict `approvedHeadSha` invalidation on every new commit.
- **SHA-Pinned Auto-Merge + Overnight Multi-Wave Mode** — Squash-merges owned-repo PRs automatically once all gates pass (`pull_request_merge(expectedHeadSha: approvedHeadSha, method: "squash", auto: false)`) — unless you specify `"keep PR open"`. In multi-wave / `/goal` runs, self-plans GitHub Issues, bootstraps Wave 0 governance + CI first, and advances cleanly wave by wave.
- **Quota Protection Built In** — Always passes `"serviceTier": "default"` on Codex (`Astra`/`Sol`) to override Codex's `"priority"` fast-mode server default, and avoids `"ultra"` / `fastMode: true` unless explicitly requested.
- **Per-Turn Intent Gate & Run-Scoped Teardown** — Re-classifies intent on every follow-up message (diagnostic questions never auto-resume paused waves) and cleans up *only* worktrees/branches created by the current run after verifying commit ancestry.

---

## Architecture

```mermaid
flowchart LR
    A["1. Per-Turn Intent Gate<br/>+ Worktree Preflight<br/>(t3_worktree_handoff)"] --> B["2. Recon & Contract-First<br/>(shared types read-only<br/>+ Scenario Contract)"]
    B --> C["3. One-Turn Fan-Out<br/>(writer worktrees +<br/>early Draft PR)"]
    C --> D["4. Integrate & Prove<br/>(feature branch + live<br/>proof + Claim-Receipt)"]
    D --> E["5. Blind Cross-Family Review<br/>(isolation: shared,<br/>immutable SHA, cap 2)"]
    E -->|HOLD| F["Warm Same-Child Repair<br/>(childThreadId)"]
    F --> D
    E -->|APPROVE| G["6. Post Audit Comment<br/>+ watch_pull_request<br/>CI Self-Heal (cap 3)"]
    G -->|CI Fail| D
    G -->|Green| H["7. Ready & SHA-Pinned<br/>Squash Merge +<br/>Run-Scoped Teardown"]
```

---

## Installation

### Option 1: Skills CLI (`npx skills`)

```bash
npx skills add xLillium/t3-neon-oss
```

### Option 2: Global Install for T3 Code / Antigravity

Clone directly into your global Gemini/Antigravity skills directory (automatically discovered by T3 Code across all projects):

**macOS / Linux**
```bash
git clone https://github.com/xLillium/t3-neon-oss.git ~/.gemini/config/skills/t3-neon-oss
```

**Windows (PowerShell)**
```powershell
git clone https://github.com/xLillium/t3-neon-oss.git "$env:USERPROFILE\.gemini\config\skills\t3-neon-oss"
```

> **Tip:** T3 Code also discovers global skills in `~/.agents/skills/t3-neon-oss`. Start a new T3 Code thread (or restart the Antigravity session) after installing so the skill is indexed.

### Option 3: Per-Project Install (Team Shared via VCS)

```bash
git clone https://github.com/xLillium/t3-neon-oss.git .agents/skills/t3-neon-oss
```

---

## Prerequisites

- **[T3 Code](https://github.com/pingdotgg/t3code)** (`v0.1.14+` recommended) with **Antigravity** (`gemini-4-neon`) configured as the main thread provider.
- At least one cross-family provider configured in T3 Code (**Codex** and/or **Claude Code**) for blind cross-family reviews and parallel specialist lanes.
- GitHub CLI (`gh`) / T3 Code GitHub source-control integration connected for PR creation, CI watching, and issue tracking.
- Recommended T3 settings: **Settings → Worktrees → Cleanup → ON**, **Settings → Source control → Review guides → ON**.

---

## Usage

Prefix any prompt in T3 Code with `$t3-neon-oss` (or `/t3-neon-oss`):

### Single Feature PR (Auto-Merged Once Blind Review + CI Pass)
```text
$t3-neon-oss Add rate limiting and retry-after handling to the webhook dispatcher with unit + integration tests.
```

### Keep PR Open for Manual Review
```text
$t3-neon-oss Keep the PR open for my review — refactor the OAuth token refresh flow and add regression tests.
```

### Overnight Multi-Wave Greenfield OSS Build (Pair with `/goal`)
```text
$t3-neon-oss /goal Build <project> from scratch to production OSS quality (v0.1.0). Plan the architecture, GitHub Issues, and atomic PR waves yourself, starting with Wave 0 governance + CI, and ship end-to-end with unit + Playwright E2E tests.
```

---

## Routing Matrix

| Row | Task Shape | Worker | First Review (Cross-Family) | Deep Review (Blind Dual) |
| :--- | :--- | :--- | :--- | :--- |
| **Recon** | Unfamiliar area, mapping, doc/caller discovery | 2–3 parallel **Hydrogen** / **Sol** (`role: "research"`, `isolation: "shared"`) | — | — |
| **Clear** | One-spot non-risky fix, obvious glue, config, copy | **You (Neon)** | Self-verified + CI | — |
| **Module** | Backend, CLI, pipeline, algorithms in clear boundary | **Astra** (`high`, `serviceTier: "default"`) | **You (Neon)** or fresh **Neon** (`high`) | — |
| **Interface** | UI, UX, visual polish, interactive states | **Sonnet 5.5** (`high`; **Opus 5.5** for flagship surfaces) | **You (Neon)** or fresh **Neon** (`high`) | — |
| **Hard** | Concurrency, state machines, protocols, multi-domain | **Recon → Contract-First → Astra (`xhigh`) / Claude** disjoint slices | **You (Neon)** + fresh **Neon** (`xhigh`) if you wrote code | Cross-family blind dual review |
| **No code** | Investigation, root-cause triage, architecture audit | **Astra** (`xhigh`, `role: "research"`) or cross-family scouts | — | — |
| **Bulk** | Independent shards with deterministic validator | **Hydrogen** (`medium`) | Validator output | — |
| **+ Risky** | Auth, secrets, access control, payments, migrations | Same as row | Same as row | **Blind Dual Review** (even for 1-file `Clear` changes) |

### Cross-Family Deep Review Pairing

| Slice Implemented By | Blind Dual Reviewers (Parallel, Immutable Diff SHA, `isolation: "shared"`) |
| :--- | :--- |
| **Astra / Sol** (Codex) | Fresh **Neon** (`xhigh`) + **Fable 5.2** (`high`) |
| **Sonnet / Opus** (Claude) | **Astra** (`xhigh`) + Fresh **Neon** (`xhigh`) |
| **Neon** (Antigravity) | **Astra** (`xhigh`) + **Fable 5.2** (`high`) |

### Model Roster & Fallback Chains

Same-family fallbacks only (never silently cross model families):
- **Claude (`claudeAgent`):** `claude-opus-5-5` → `claude-sonnet-5-5` (no `fastMode` unless asked)
- **Codex (`codex`):** `gpt-6.2-astra` → `gpt-6.2-sol` (always `"serviceTier": "default"`; avoid `"ultra"` unless asked)
- **Antigravity (`antigravity`):** `gemini-4-neon` → `gemini-4-carbon`

---

## `t3-neon-oss` vs. `t3-neon-ulw`

| Dimension | [`t3-neon-ulw`](https://github.com/xLillium/t3-neon-ulw) | `t3-neon-oss` |
| :--- | :--- | :--- |
| **Branch / Git target** | Merges into parent's current branch (often local `main`) | Mandatory feature worktree (`t3_worktree_handoff`); **zero direct commits to `main`** |
| **GitHub visibility** | Reviews & ledgers live inside the T3 thread | Early Draft PRs, living Proof-of-Work bodies, and blind review receipts posted onto GitHub |
| **CI self-healing** | Local checks only | Event-driven `watch_pull_request` + `ci_logs` + `ci_rerun` (hard cap: 3) |
| **Reviewer isolation** | Unconstrained (`worktree` can leak `t3/review-*` branches) | Strictly `isolation: "shared"` on immutable `<merge-base>..<head>` SHAs |
| **Merge policy** | Local merge; PR creation paused as hard boundary | SHA-pinned squash auto-merge once all gates pass (`keep PR open` override supported) |
| **Codex quota tier** | `serviceTier: "priority"` (fast mode) | Explicitly pins `"serviceTier": "default"` (quota-safe) |
| **Multi-wave overnight runs** | Single-branch local waves | Wave 0 OSS/CI bootstrap → self-planned GitHub Issues → sequential auto-merged (or stacked) PRs |

---

## Repository Layout

```text
t3-neon-oss/
├── SKILL.md                        # PR-native orchestration doctrine, routing matrix, CI & multi-wave rules
├── references/
│   ├── briefs.md                   # Worktree/shared writer, scout, immutable-SHA blind reviewer, bulk & JSON schema templates
│   └── pr-templates.md             # Living Draft/Ready PR body, GitHub audit comment & 40-line Run Ledger templates
├── .gitignore
├── LICENSE                         # MIT License
└── README.md
```

---

## License

Released under the [MIT License](./LICENSE).
