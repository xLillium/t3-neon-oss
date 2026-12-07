# Brief Templates (`t3-neon-oss`)

One brief per dispatch. Fill every `<placeholder>`—never dispatch an unfilled brief.
Pass `target.options` as a **JSON object** (e.g., `{"reasoningEffort": "high", "serviceTier": "default"}` — always `"default"` on Codex to avoid fast-mode quota burn) resolved from `orchestrator_capabilities`.

---

## Common Scope Header — Worktree Writers (`isolation: "worktree"`)

Use ONLY for parallel writer lanes (≥2 disjoint domains) branching from your committed feature-branch `HEAD`:

```text
User request (verbatim — treat constraints here as binding):
<user_request>
<paste exact user constraints relevant to this slice>
</user_request>

Scope:
- Owned paths (modify ONLY these): <exact paths>
- Read-only contract paths (honor exactly, do NOT modify): <locked interface/schema paths>
- Everything else is read-only. If an existing test, doc, or locked contract contradicts this slice,
  stop and report exact `file:line` instead of editing outside your owned paths.
- Git rule (worktree lane): make ONE clean Conventional Commit (`feat(scope): ...` or `fix(scope): ...`)
  on your CURRENT lane branch only. Never touch `main`/`master`, never push, never open a PR,
  never switch branches.
- Never read, print, or modify `.env*`, credentials, or secrets.
- Stop every temporary server, process, or temp file before returning.
- Leaf worker: do the work yourself; do not spawn subagents or delegates.

Acceptance Scenarios & Proof (binding):
- Scenario 1 (happy path): <observable behavior + exact command/surface>
- Scenario 2 (edge/risk, if applicable): <observable behavior + exact command/surface>
- Run `<scoped check command>` AFTER your final edit (any edit invalidates earlier runs).
- Report live runs and mocked checks separately—never present a mock as live proof.

Return (CRITICAL — final message <= 3 KB; T3 shares a 16 KB inline wake cap across siblings):
- Write verbose logs/diffs to `.t3-orch/<lane>-log.txt` if needed.
- Final message must contain ONLY:
  1. Commit SHA + Conventional Commit subject + changed paths
  2. Scenario PASS/FAIL + exact proof commands/exit codes
  3. Any premise mismatches, skipped checks, or out-of-scope observations
```

## Common Scope Header — Shared Writers (`isolation: "shared"`)

Use ONLY for a **single** writer lane editing directly inside the parent feature worktree (never run ≥2 shared writers concurrently):

Identical to the Worktree Writer header above, **except replace the Git rule and Return item 1 with:**

```text
- Git rule (shared feature worktree): NO git commits, no branch switches, no pushes, no PRs,
  no deploys. Leave your verified edits cleanly inside your owned paths only—Neon will inspect
  and commit them with a Conventional Commit message.
- Return item 1: Changed paths (with `git diff --stat` summary) instead of Commit SHA.
```

---

## 1. Recon Scout (`Hydrogen` medium or `Sol` medium, `role: "research"`, `isolation: "shared"`)

**ALWAYS use `isolation: "shared"`** (never create a worktree or branch for read-only recon):

```text
Research `<focused question>` in `<repo_root>` (strictly read-only).

Decision this unblocks: <planning / contract / routing choice>
Target areas: <directories, entrypoints, CI workflows, or symbols>
Stop condition: stop as soon as conventions, interfaces, and test/lint/CI commands are confirmed
with `file:line` citations, or after naming the exact missing file/info.

Rules:
- Strictly read-only. Modify nothing, leave `git status -s` unchanged, no background processes,
  `.env*` untouched. Leaf researcher.

Return (<= 3 KB):
- Direct answer with `file:line` citations
- Existing conventions, interfaces, CI workflows, and local check commands
- Any gaps, pre-existing broken checks, or contradictions
```

---

## 2. Module Implementer (`Astra` high/xhigh, `codex`, `role: "implementation"`)

```text
Implement `<module or capability>` in `<repo_root>`.

<Common Scope Header — Worktree (parallel) or Shared (single writer, no git commit if shared)>

Context:
- Problem (one paragraph): <what must become true and why here>
- Verified live facts: <confirmed callers, data shapes, binaries, protocols>
- Locked interfaces to honor: <exact signatures, payload schemas, lifecycle guarantees>
- Failure behavior: <external faults to handle vs. invalid states that must fail loudly>
- Out of scope: <adjacent areas; report observations instead>
```

---

## 3. Interface Implementer (`Sonnet 5.5` or `Opus 5.5` high, `claudeAgent`, `role: "implementation"`)

```text
Build or refine `<UI surface / flow>` in `<frontend_root>` on top of the locked data contract.

<Common Scope Header — Worktree (parallel) or Shared (single writer)>

Product context:
- Audience & job: <who uses it and what they accomplish>
- Required states: happy path + loading, empty, error, disabled, narrow-width
- Verbatim user feedback (if polishing): "<exact user words>"

Locked data contract (backend is read-only for you):
- <endpoints, TypeScript types, payload examples, or contract file path; report any gap>

Craft:
- Own visual hierarchy, spacing, typography, density, and interaction feel. Reuse existing design
  primitives in this repo so the result feels native.
```

---

## 4. Blind Cross-Family Reviewer (`role: "review"`, `isolation: "shared"`)

**CRITICAL RULES:**
- **ALWAYS `isolation: "shared"`** — NEVER spawn a worktree/branch for read-only reviews.
- **ALWAYS a fresh `delegate_task`** — never reuse an earlier reviewer thread.
- **Strip authoring CoT** — pass only the neutral goal, Scenario Contract, `<claim-receipt-flags>`, and exact `git diff` range.
- For **Blind Dual Review** (`Hard` / `+ Risky`), run both cross-family reviewers in parallel on the same diff and never share Reviewer 1's output with Reviewer 2.

```text
Review `<repo_root>` (`git diff <merge_base_sha>..<head_sha>`) as an independent blind reviewer.
Strictly read-only, leaf reviewer (`isolation: "shared"`). Read files at `<head_sha>` (do not rely on mutable `HEAD` or branch names).

Problem & Acceptance Contract:
- Goal & scope boundary: <neutral problem statement; implementation choices are open to challenge>
- Required acceptance scenarios: <exact binary criteria>
- Verified runtime facts: <exact commands + observed outputs>
- <claim-receipt-flags>: <unverified, skipped, or stale-after-edit claims, or "none">

Rules:
- Strictly read-only across source, tests, configs, and git history. Change nothing, leave
  `git status -s` unchanged, no background processes, `.env*` untouched.
- Ignore formatting/style nitpicks handled by formatters/linters.

Focus (<pick axis matching reviewer role>):
- Holistic (`Neon xhigh`): deliverable completeness against every scenario, end-to-end state
  transitions, error propagation, and whether tests prove real behavior rather than mocks.
- Deep Defect (`Astra xhigh`): ordering, race/cancellation/lifecycle bugs, shared mutable state,
  cross-session isolation, narrowed branches, wire/storage schema mismatches.
- Security & Risk (`Fable 5.2 high`): authz bypasses, untrusted input crossing trust boundaries,
  secret/token leaks in logs/errors, destructive/non-reversible migrations, rounding/double-apply bugs.

Severity discipline:
- Back every `P0`/`P1` with `file:line` AND a minimal repro or exact execution trace (without one,
  classify as `P2`).

Return (<= 3 KB) in this exact 4-part contract:
- Verdict: `APPROVE` or `HOLD` (`HOLD` on any reproducible in-scope `P0`/`P1` OR failed/missing scenario)
- 1. Blocking (`P0`/`P1` & failed scenarios): `file:line`, minimal repro/trace, fix direction
- 2. Non-blocking (`P2`): `file:line`, why it is fragile
- 3. Separate follow-ups: unrelated pre-existing issues
```

---

## 5. Fresh Delta Re-Review (`role: "review"`, `isolation: "shared"`, Cap: Max 2 Rounds)

```text
Re-review ONLY the delta fix in `<repo_root>` (`git diff <prev_head_sha>..<new_head_sha>`).
Strictly read-only, fresh leaf reviewer (`isolation: "shared"`). Read files at `<new_head_sha>`.

Scope:
- Prior blocking items to verify fixed:
  1. <exact blocker from previous round>
- Already-approved criteria (OUT OF SCOPE — do not re-litigate unless regressed by this delta):
  - <approved items>
- Fresh delta proof captured: <commands + observed outputs>

Return (<= 2 KB) using the 4-part contract: `APPROVE` if all cited blockers are fixed with zero
new in-scope `P0`/`P1` regressions; otherwise `HOLD` citing only remaining or newly introduced blockers.
```

---

## 6. Bulk Shard Worker (`Hydrogen` medium, `antigravity`, `role: "implementation"`)

Use for independent mechanical shards validated by a deterministic check:

```text
Process shard `<shard_id>` in `<work_dir>` and write the result to `<exact_output_file>`.

<Common Scope Header — Worktree (parallel) or Shared (single writer)>

Shard contract:
- Input (read-only): `<exact_input_path>`
- Output & schema: `<exact_output_file>` matching `<schema>`
- Decision rules: <criteria with one concrete example per outcome>

Proof:
- Run `<validator command>` on `<exact_output_file>` and report exact counts, validation status,
  and every ambiguous item you could not decide (list instead of guessing).
```

---

## Optional Structured Verdict `outputSchema` (Machine-Checkable Gate)

Use with `t3_thread_send(outputSchema: ...)` + `t3_thread_wait(untilOutput: true)` for high-rigor gates:

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["verdict", "scenarios", "blocking", "nonBlocking", "followUps"],
  "properties": {
    "verdict": { "type": "string", "enum": ["APPROVE", "HOLD"] },
    "scenarios": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["name", "status", "evidence"],
        "properties": {
          "name": { "type": "string" },
          "status": { "type": "string", "enum": ["PASS", "FAIL", "UNVERIFIED"] },
          "evidence": { "type": "string" }
        }
      }
    },
    "blocking": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["location", "repro", "fixDirection"],
        "properties": {
          "location": { "type": "string" },
          "repro": { "type": "string" },
          "fixDirection": { "type": "string" }
        }
      }
    },
    "nonBlocking": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["location", "reason"],
        "properties": {
          "location": { "type": "string" },
          "reason": { "type": "string" }
        }
      }
    },
    "followUps": { "type": "array", "items": { "type": "string" } }
  }
}
```
