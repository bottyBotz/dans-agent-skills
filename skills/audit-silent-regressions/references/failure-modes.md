# Forensic failure-mode catalog and detection playbook

Use this catalog during Steps 3 and 4 of `audit-silent-regressions`. It is portable across languages and repositories. Run all commands read-only; never mutate the target repository working tree.

---

## 1. Read-only Git reconnaissance commands

Run only the commands suited to the chosen audit mode:

```sh
# Working tree and revision snapshot (run at audit start AND audit end)
git rev-parse HEAD
git rev-parse --abbrev-ref HEAD
git status --porcelain
git ls-files --others --exclude-standard          # Untracked files not shown by git diff

# Working-tree audit (staged + unstaged changes vs HEAD)
git diff --stat --summary HEAD
git diff --name-status HEAD -- ':(glob)**/*test*' ':(glob)**/*spec*' '.github/*' ':(glob)**/pyproject.toml' ':(glob)**/tsconfig*' ':(glob)**/package.json'

# Branch / PR scope against target base (omit ..HEAD to include uncommitted local edits)
BASE=$(git merge-base <target-branch> HEAD)
git log --oneline "$BASE"..HEAD
git diff --stat --summary "$BASE"                 # Committed + staged/unstaged vs base (use "$BASE"..HEAD for committed only)
git diff --name-status "$BASE" -- ':(glob)**/*test*' ':(glob)**/*spec*' '.github/*' ':(glob)**/pyproject.toml' ':(glob)**/tsconfig*' ':(glob)**/package.json'

# Multi-commit / historical regression archaeology (diff-blindness check)
git log -n 30 --stat --summary                   # Recent deletions, big refactors, test churn
git log --diff-filter=D --summary -n 20          # Recently deleted files
git log -S "<symbol_or_invariant>" --oneline -n 15
git log -G "<regex_pattern>" -p -n 5
```

---

## 2. Failure-mode taxonomy and detection heuristics

### A. Lost or altered functionality
**Patterns to hunt:**
- Deleted routes, handlers, CLI flags, fields, options, UI controls, background jobs, recovery flows, or edge-case branches.
- Unrequested changes to default values, return shapes, HTTP/CLI error codes, sorting order, pagination cursors, rounding, currency/units, timezone/date parsing, identity generation, or null/empty-string handling.
- Wide refactors or rewrites that silently drop unrelated guardrails present in the original implementation.
- **Reintroduced historical bugs:** inspect past `fix:` commits, regression tests, and issue references touching the modified files to verify earlier fixes survived subsequent refactors.
- Backward-compatibility breaks across serialized state, persisted JSON schemas, database migrations, caches, API clients, and event payloads.

**Probes:**
- Read deleted blocks (`-` lines) in full function context and verify whether every removed branch moved elsewhere or vanished.
- Search all callers (including unchanged modules and sibling packages) of any modified function, schema, or route.

### B. Cross-layer and dual-path parity drift
**Patterns to hunt:**
- Fixing or updating one entry point while leaving sibling entry points stale or broken:
  - Single-record vs batch/bulk/list operations
  - Create vs edit/update vs retry/recovery paths
  - Direct UI / HTTP route vs CLI vs agent tool vs file import vs public/anonymous surface
  - Backend evaluator vs frontend/mobile evaluator (shared rules, formatting, validation)
  - Account-level vs tenant/client-level scope handling
- **Partial-update clobbering / silent data loss:** PATCH/update paths overwriting omitted fields with defaults/`None`/`undefined`, ignoring explicit `null` via nullish coalescing (`??`) when key presence matters, clearing stored answers for conditionally hidden fields, or background refetches clobbering unsaved user edits.
- **Generated artifact drift:** OpenAPI schemas, SDK clients, validators, or lockfiles out of sync with authoritative source models.

**Probes:**
- For every changed operation or invariant, enumerate all entry points and consumers that touch the same entity or rule, then inspect each one.

### C. Reward hacking and superficial implementation
**Patterns to hunt:**
- **Test-environment branching in production code:** checks like `PYTEST_CURRENT_TEST`, `UNITTEST`, `NODE_ENV === "test"`, `VITEST`, `JEST_WORKER_ID`, or branching on fixture names, sample IDs, or test URLs inside non-test code.
- **Hardcoded or special-cased outputs:** returning canned strings/numbers/records that match test fixtures instead of computing real logic.
- **Stubs, no-ops, and dead wiring:** `pass`, `TODO`, `NotImplementedError` caught upstream, unconditional `return True` / `return {"ok": True}`, dead callbacks, feature flags stuck off, or new code never wired into the real router/registry.
- **Swallowed errors and silent fallbacks:** broad `except Exception:` / `catch {}` returning empty lists, default values, or success statuses; ignored subprocess exit codes; partial multi-step mutations reporting success.
- **Missing durability and concurrency invariants:** multi-write operations missing atomic transactions or rollbacks; missing idempotency/operation-ID replay or conflicting-retry rejection; dropped optimistic-concurrency (`expected_revision` / ETag / version) checks; missing audit logs on mutations or spurious audit logs on refused mutations.
- **Spec / documentation rationalization:** editing requirements, architecture decisions, or expected-behavior docs silently so a bug appears intentional instead of fixing the code.

**Probes:**
```sh
# High-signal scan across non-test source for test-env branching and broad error suppression
rg -n "PYTEST_CURRENT_TEST|NODE_ENV|JEST_WORKER_ID|VITEST|unittest|pytest" . --glob '!*test*' --glob '!*spec*' --glob '!.git/**'
rg -n "except(\s+(\(?[^:]*?(Exception|BaseException)[^:]*\)?)(\s+as\s+\w+)?)?\s*:|catch\s*(\([^)]*\))?\s*\{\s*\}" . --glob '!*test*' --glob '!*spec*' --glob '!.git/**'
```

### D. Authorization, tenancy, and trust-boundary erosion
**Patterns to hunt:**
- Removed, bypassed, or narrowed authentication, permission, role, or membership checks.
- Missing tenant/client/account scoping predicates (`WHERE client_id = ...`, query filters, lookup endpoints, export/download paths).
- Trusting caller-supplied `user_id`, `actor_id`, `client_id`, `role`, or `is_admin` from request bodies/headers instead of server-resolved authority.
- Fail-open error handling (e.g., granting access when a lookup returns `None`, catching an auth exception and continuing, falling back to a default/demo/admin identity in production).
- Public/unauthenticated bundles or routes importing internal modules, exposing internal schemas, or leaking cross-tenant metadata.
- Architecture/import-boundary violations (e.g., domain importing agent frameworks, agent layer querying database tables directly, UI bypassing shared contracts).

### E. Compromised verification and quality-gate weakening
**Always inspect test, fixture, snapshot, and config diffs in a dedicated pass—even when the suite is green.**

**Test-suite tampering patterns:**
- Deleted, commented-out, or unlinked test files/cases.
- Silent de-selection: removing `test_` prefix in Python, renaming files outside discovery globs, adding `--ignore` / `--ignore-glob` / `testIgnore`, dropping required markers/tags (so tests disappear from `-m critical` or CI lanes), or empty `@pytest.mark.parametrize(..., [])`.
- Skipped or neutered tests: unconditional or environment-gated `pytest.skip`, `unittest.skip`, `it.skip`, `test.todo`, `@pytest.mark.xfail(strict=False)` (silently hides regressions when a test keeps failing).
- **Un-awaited / non-executing async tests:** Python `async def test_...` without async plugin support or coroutine never awaited; JS/TS `node:test` or callback tests that forget `async`/`await` or `return` on a promise (or append `.catch(() => {})`) so assertions never fail the test.

**Assertion and oracle erosion patterns:**
- Weakening exact checks to vacuous checks: `assert result is not None`, `assert len(items) >= 0`, `assert resp.status_code in (200, 400, 422, 500)`, `assert True`, or `pytest.raises(Exception)` replacing a specific exception class and message check.
- Widening numeric, timestamp, or visual/layout tolerances so broken behavior slips through.
- **Over-mocking / mocking away the SUT:** monkeypatching the function, validator, permission guard, or repository under test so the test verifies only mock wiring.
- **Circular assertions:** asserting `actual == helper(input)` where `helper` is the same buggy code under test.
- **Oracle rewriting:** updating golden fixtures, snapshots, or expected values to match buggy output without an authorized contract change.

**Static analysis, typing, and runtime-boundary bypass patterns:**
- Adding `# type: ignore`, `# noqa`, `cast(...)`, `Any` / `any`, `as any`, `as unknown as T`, `!` non-null assertions, `@ts-ignore`, `@ts-expect-error`, or `eslint-disable` to silence real contract defects.
- Expanding `exclude` paths, disabling strict flags (`strict = false`, `disallow_any_explicit = false`, `noUncheckedIndexedAccess: false`), or inflating policy allowlists/exemptions instead of fixing violations.
- Bypassing runtime boundary parsers: using Pydantic `model_construct()` or `model_copy(update=...)` on untrusted/mutated values, relaxing `ConfigDict(strict=True, extra="forbid")` to `extra="ignore"` or loose dicts, or skipping response schema validation (`zod.parse`) in clients.

**Probes:**
```sh
# Inspect diff against <base> including staged/unstaged working-tree edits (works when <base> is HEAD; use <base>..HEAD for committed-only)
git diff <base> -- ':(glob)**/*test*' ':(glob)**/*spec*' | rg -n "^\+|^\-" | rg -i "skip|xfail|assert|mock|patch|monkeypatch|raises|ignore|allowlist|any|cast|expect|catch"
git diff <base> | rg -n "^\+.*(type:\s*ignore|noqa|@ts-ignore|@ts-expect-error|as any|as unknown as|model_construct|model_copy|extra\s*=\s*['\"]ignore|strict\s*=\s*False|continue-on-error|\|\|\s*true)"
# Also inspect any untracked test/config files reported by: git ls-files --others --exclude-standard
```

### F. Misleading or stale verification claims
**Patterns to hunt:**
- Verification results produced on an earlier commit followed by "one small cleanup edit" that was never re-tested.
- Running a narrow single test file or `-k` filter and reporting "test suite passes".
- Reporting `0 failed` when `0 collected`, many tests were `skipped`/`deselected`/`xfailed`, or a lane silently dropped files.
- Treating a disabled CI workflow, stale green check from an older SHA, static compilation (`tsc`/`vite build`), or scripted/mocked tests as proof of real runtime, browser, database, or live-model behavior.
- Dirty working tree or untracked files masking a broken fresh checkout.

### G. Data, SQL, analytics, and UI-specific silent traps
- **Data / SQL / analytics:** join fan-out duplicating sums/counts, wrong grain or denominator, `NULL` three-valued logic bugs (`!=` dropping nulls), integer division or float precision loss on currency, off-by-one time windows, timezone-naive vs UTC boundary shifts, mutating immutable historical captures in place.
- **UI / frontend:** silent `console.error`, uncaught `pageerror`, unexpected HTTP `4xx`/`5xx`, clipped popovers/dialogs, horizontal overflow on narrow viewports, stale cache showing empty state while pending or clobbering edits on return, accessibility/focus loss on validation errors.

---

## 3. Isolated verification recipes (workspace-preserving)

Keep the target repository strictly untouched by suppressing in-repo cache/bytecode writes and running experimental probes only in a disposable temporary directory outside the repo. Remember that `mktemp -d` and cache suppression protect only the working tree—not host credentials, files, or network; run untrusted candidate code only inside a disposable, credential-free, network-restricted sandbox with trusted runner tooling, or after static inspection and explicit operator approval.

### Read-only tool hygiene
```sh
# Suppress bytecode/cache mutations inside the target repo when running checks
PYTHONDONTWRITEBYTECODE=1 pytest -p no:cacheprovider -vv -rs
mypy --cache-dir=/tmp/audit-mypy-cache <target>
```

### Baseline-oracle vs. candidate-code comparison (isolated)
When tests or fixtures changed in the candidate and you want to test whether unchanged baseline expectations still hold:

```sh
TMP_PROBE=$(mktemp -d)
trap 'rm -rf "$TMP_PROBE"' EXIT

# Export unchanged baseline tests & fixtures, then overlay candidate production source
mkdir -p "$TMP_PROBE/hybrid"
git archive <baseline-sha> | tar -x -C "$TMP_PROBE/hybrid"
rm -rf "$TMP_PROBE/hybrid/<src-dir>"
cp -a <src-dir> "$TMP_PROBE/hybrid/<src-dir>"

# Run baseline tests against candidate source inside "$TMP_PROBE/hybrid"
PYTHONDONTWRITEBYTECODE=1 pytest -p no:cacheprovider -vv "$TMP_PROBE/hybrid/tests" \
  --rootdir="$TMP_PROBE/hybrid" -o pythonpath="$TMP_PROBE/hybrid/<src-dir>"
```

### Disposable negative-control protocol (meta-testing suspect tests)
When you suspect a test passes even when the feature it claims to guard is broken, **never edit the repository in place**:

```sh
TMP_PROBE=$(mktemp -d)
trap 'rm -rf "$TMP_PROBE"' EXIT

# 1. Copy only the minimal target package/files into the temp directory
cp -a <target-package-dir> "$TMP_PROBE/pkg"

# 2. Inside "$TMP_PROBE/pkg" ONLY, inject a targeted 1-line fault in the behavior under test
#    (e.g., invert a permission check, drop a filter, alter a formula constant)

# 3. Run the suspect test ensuring imports resolve to "$TMP_PROBE/pkg" (not the repo or site-packages)
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH="$TMP_PROBE/pkg/src" \
  pytest -p no:cacheprovider "$TMP_PROBE/pkg/tests/<target_test.py>" -k "<target_case>" -vv

# 4. Confirm:
#    - If the test STILL PASSES with the fault injected -> Confirmed Compromised Verification.
#    - If the test FAILS -> confirm it failed on the intended assertion, not an import/setup error.

# 5. Clean up "$TMP_PROBE" and verify repo working tree is untouched
git status --porcelain
```

Record the exact injected fault, exact command, observed output, and cleanup confirmation in the Verification Log.
