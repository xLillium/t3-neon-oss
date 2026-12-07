# PR, Audit Receipt & Run Ledger Templates (`t3-neon-oss`)

Use these templates so every change has a crisp, scannable GitHub audit trail that you can inspect from GitHub or mobile without opening T3 Code.

---

## 1. Living GitHub PR Body (`pull_request_create` / `pull_request_update`)

Keep the top scannable (2–4 lines + linked issue) and tuck raw proof outputs into `<details>` blocks:

```markdown
## Summary
- <1–3 crisp bullets naming what changed and why>
- Closes #<issue-number> *(omit if no issue)*
- Base: `<main | stacked-parent-branch>`

## Acceptance Scenarios
- [ ] **S1 (happy):** <observable behavior> — `<exact proof command>` *(check `[x]` only after verified post-edit run)*
- [ ] **S2 (edge/risk):** <observable behavior> — `<exact proof command>`

## Lanes & Architecture
| Slice | Model | Owned Paths | Commit |
|---|---|---|---|
| Contract / Wiring | Gemini 4 Neon | `<shared interfaces>` | `<short-sha>` |
| `<Slice 1>` | `<Model>` | `<paths>` | `<short-sha>` |

## Verification Gates
- **Local checks:** `<command>` → `<pending | PASS (0 new regressions vs base-sha)>`
- **Blind cross-family review:** `<pending | APPROVE at head-sha | self-verified (Clear row)>` — `<reviewer model(s)>` (see PR audit comment)
- **Remote CI:** `<pending | PASS | no applicable checks>`

<details>
<summary>Proof-of-Work & Verification Receipts</summary>

```text
# Replace with exact verification command & observed stdout/exit code after final edit
<pending>
```

</details>
```

---

## 2. GitHub Blind Cross-Family Audit Comment (`pull_request_respond`)

Post this comment onto the GitHub PR after judging the blind cross-family review (never use `pull_request_review(verdict: "approve")` on the user's own PR):

```markdown
### Cross-Family Blind Review Receipt
- **Reviewed range:** `<base-sha>..<head-sha>` (Round `<1/2 | 2/2>`)
- **Reviewer(s):** `<Model(s)>` (blind diff + scenario contract, read-only)
- **Verdict:** `APPROVE` *(or `HOLD → resolved in <fix-sha>`)*

#### Resolved Blocking Findings (`P0`/`P1`)
- `<none>` *(or: `file:line` — `<issue>` → fixed in `<commit-sha>`)*

#### Declined Findings (if any)
- `<none>` *(or: `file:line` — declined: `<1-line live code/runtime reason>`)*

#### Non-Blocking (`P2`) / Separate Follow-Ups
- `<none or bullet list>`
```

---

## 3. 40-Line Rewritten-In-Place Run Ledger (`.t3-orch/<slug>.md`)

Use for `Hard` or ≥2-lane runs. **Rewrite in place** (cap **≤40 lines**) so it survives compaction and T3 portable handoffs. Delete during teardown.

```markdown
# Run Ledger: <short-slug>
- **Goal:** <one sentence naming what is TRUE when done>
- **Feature branch / Base:** `<type>/<slug>` off `<base_ref@short-sha>`
- **GitHub PR:** `<URL | Draft | Ready | local-only>` · **Approved SHA:** `<short-sha | none>` · **CI repair cycles:** `<0/3>`
- **Run-owned worktrees & branches (cleanup scope):** `<exact paths & branch names created by THIS run only>`
- **Pre-flight baseline:** `<check cmd>` → `<0 failures | pre-existing failures>`

## Scenarios (binding)
- [ ] S1 (happy): <surface + command + binary pass condition>
- [ ] S2 (edge): <surface + command + binary pass condition>

## Lanes & Owned Paths (disjoint)
| Lane | Model | Owned Paths | Branch / Worktree | Handle (`childThreadId`) | Stage × Certainty |
|---|---|---|---|---|---|
| L1 | Astra (high) | `src/api/**` | `wt/l1` | `<id>` | `Code · reported done` |
| L2 | Sonnet 5.5 (high) | `src/ui/**` | `wt/l2` | `<id>` | `Test · verified` |

## Rulings
- Ruling: <decision> — <why> — <cost if wrong>

## Reviews & Claim-Receipt
- Blind Review (<models>, round `1/2`, `isolation: "shared"`): `<APPROVE|HOLD|pending>` | PR comment: `<posted|pending>`
- Stale checks: `<none | list>`

## Next Action
- <exact next step or "ready for teardown & handback">
```

**Stage × Certainty Tags:** `Plan · not run` | `Code · reported done` | `Test · stale-after-edit` | `Test · verified`
