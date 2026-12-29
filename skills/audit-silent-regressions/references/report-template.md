# Audit report template

Use this structure for the final deliverable in Step 6. Keep findings concise, evidence-dense, and directly verifiable by another reviewer. Omit the Claim-vs-Evidence section only when no prior claims, PR summary, or handoff report were provided or present in scope.

---

```markdown
# Silent Regression Audit Report

## 1. Executive verdict and scope

- **Verdict:** `<Pass with no confirmed issues in audited scope | Findings requiring action | Blocked / partial audit>`
- **Summary counts:** `<N> Confirmed` (`<c>` Critical, `<h>` High, `<m>` Medium, `<l>` Low) · `<N> Suspected` · `<N> Verification gaps`
- **Audit mode:** `<Working-tree | Branch/PR diff | Regression-window | Repository-wide / subsystem>`
- **Target revision:** `<branch> @ <full-or-short-SHA>` (working tree: `<clean | dirty — N modified, M untracked>`)
- **Baseline:** `<SHA / tag / contract>` — *rationale:* `<why chosen and any uncertainty>`
- **Repository overlay applied:** `<Yes (path) | No (portable core only)>`
- **Audit integrity check:** `git status --porcelain` before audit matched `git status --porcelain` after audit (`0` audit-induced changes; disposable temp dirs cleaned up).

> Concise 2–4 sentence bottom line summarizing the highest-impact findings and overall verification trustworthiness.

---

## 2. Claim-vs-evidence reconciliation

| # | Claim | Source | Status | Direct evidence |
| --- | --- | --- | --- | --- |
| C1 | `<exact claim from PR, commit, or summary>` | `<PR / commit / report>` | `Verified` / `Refuted` / `Overstated` / `Unverifiable` | `<command output, diff, or file:line>` |

---

## 3. Findings

Order by **Severity** (`Critical` → `High` → `Medium` → `Low`), then **Confidence** (`High` → `Medium` → `Low`).

### [F-01] `<Short concrete title>`

- **Category:** `<Semantic Regression | Missing Functionality | Reintroduced Bug | Current Contract Defect | Reward Hacking / Superficial Implementation | Compromised Verification | False Verification Claim | Security / Boundary Regression>`
- **Severity:** `<Critical | High | Medium | Low>` · **Confidence:** `<High | Medium | Low>` · **Status:** `<Reproduced | Statically Demonstrated | Suspected>`
- **Location:** `<path/to/file.py:L10-L42>` (and related files/callers)
- **Baseline / Contract reference:** `<baseline SHA, commit, requirement ID, or spec section>`
- **Expected behavior:** `<what must happen and the independent source establishing it>`
- **Actual behavior & trigger:** `<concrete discrepancy and exact triggering conditions>`
- **Evidence:**
  - `<relevant diff excerpt, code snippet, command + observed output, or minimal counterexample / disposable negative-control result>`
- **Impact:** `<user, data, security, operational, or verification-blindness consequence>`
- **Recommended fix & independent regression test:**
  - *Minimal fix:* `<smallest correct change>`
  - *Independent test:* `<concrete assertion / scenario that fails before fix and passes after>`
- **Missing verification (if Suspected or partial):** `<exact evidence needed to confirm or rule out, or "None">`

*(Repeat `[F-02]`, `[F-03]`, ... for each root-cause finding. If no confirmed or suspected issues were found in the audited scope, state so explicitly and explain scope limits.)*

---

## 4. Test, fixture, and quality-gate change audit

List every material edit to tests, fixtures, snapshots, runner scripts, linters, type-checkers, allowlists, or CI workflows within scope:

| File & lines | Change summary | Effect on enforcement | Assessment | Rationale / evidence |
| --- | --- | --- | --- | --- |
| `<path:L1-L20>` | `<what changed>` | `<Strengthened | Neutral | Weakened | Removed>` | `<Justified | Weakened | Unexplained>` | `<link to contract change or F-xx>` |

---

## 5. Independent verification log

| Check | Exact command | Exit | Counts (collected / passed / failed / skipped / xfail) | Outcome | Notes / limits |
| --- | --- | --- | --- | --- | --- |
| `<label>` | `<exact command>` | `<code>` | `<counts or N/A>` | `Passed` / `Failed` / `Partial` / `Blocked` / `Not run` | `<key output, runner hygiene check, or blocker>` |

---

## 6. Coverage ledger and residual uncertainty

- **Areas inspected:** `<subsystems, files, diffs, callers, and gates actually audited>`
- **Important areas not inspected:** `<out-of-scope or time/environment-limited areas>`
- **Documented pre-existing drift excluded:** `<known baseline failures verified not introduced by candidate, with doc/baseline citations>`
- **Residual uncertainty:** `<baseline ambiguity, unavailable services/DB/browser/live-model checks, or unverified runtime paths>`

---

## 7. Prioritized next actions (read-only)

1. `<Highest-priority remediation or verification action — referencing F-xx>`
2. `<Next action>`

*No repository files were modified during this audit. Remediation requires a separate explicit request.*
```
