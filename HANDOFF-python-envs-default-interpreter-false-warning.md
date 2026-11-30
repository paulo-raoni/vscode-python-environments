# Handoff: microsoft/vscode-python-environments, issue #1925

- Fork: `paulo-raoni/vscode-python-environments`
- Fix branch: `fix/default-interpreter-false-warning` (commit `9220721`, based on upstream `main` at `637fdd1`)
- This handoff branch: `handoff/default-interpreter-false-warning` (upstream `main` + this file only)
- Prepared: 2026-11-30

## 1. Target issue and why

**https://github.com/microsoft/vscode-python-environments/issues/1925**:
"Default interpreter path ... could not be resolved" is shown for a valid path while the PET locator is still starting.

Symptom: with `python.defaultInterpreterPath` = `${workspaceFolder}/.venv/bin/python` (valid), startup shows the
warning "Default interpreter path '...' could not be resolved: Could not resolve interpreter path '...'", and then the
same `.venv` interpreter is selected anyway through auto-discovery (`source: autoDiscovery`). The log shows PET's
`configure` request timing out after 30 s, so `nativeFinder.resolve()` fails, priority 3 records `pathCannotResolve`,
and `applyInitialEnvironmentSelection` warns.

Why this one: it was the only open bug found that is small, reproducible as a unit test, unassigned, with no PR and no
claimant. The suggested candidates were all taken (see section 2).

Caveats:
- Labels: `triage-needed`. No maintainer has commented. The cause analysis comes from the reporter (the issue says it
  was prepared with AI assistance), not from a maintainer. I confirmed the code path by reading
  `src/features/interpreterSelection.ts`, and the new unit test reproduces the false warning on upstream `main`.
- **Recommendation: comment on the issue first (text in section 6), wait for a maintainer reply, then open the PR.**

## 2. Duplicate / claim check (2026-11-30)

The GitHub API for the upstream repo was not reachable from the cloud session, so all checks used the public
GitHub web pages (issue pages and `is:pr <number>` searches). Re-check right before opening the PR.

| Issue | Status found | Verdict |
| --- | --- | --- |
| #1892 (views hidden unless `useEnvironmentsExtension`) | Open PRs #2056 (PCTEJA, 2026-11-26, "Fixes #1892") and #2015 (StellaHuang95, maintainer, 2026-11-12) | Taken |
| #479 ("Auto find" in quickpick) | Open PR #2022 (mohammad-malik, 2026-11-13) | Taken |
| #1583 (CMD AutoRun overwritten) | Assigned to edvilme; open PR #2007 (hardikkaurani, 2026-11-10) | Taken |
| #1820 (Shift+Enter) | Assigned to edvilme, "We are currently working on a fix" | Taken |
| #1774 (trust, no folder) | Free, but the extension declares `untrustedWorkspaces.supported: false`; needs a design decision | Not a small fix |
| #1778, #661, #2000 | `needs proposal` / decision needed | Not a small fix |
| #1522 | Merged PR #1924 references it | Possibly fixed |
| #2026, #2053 (path quoting) | Cross-repo, maintainers actively on it | Not suitable |
| **#1925** | No assignee ever, no comments, `is:pr 1925` = 0 results, not in Development sidebar | **Free, chosen** |

## 3. What changed

`src/features/interpreterSelection.ts` (`resolvePriorityChainCore`, +23 lines):
- When priority 3 (`python.defaultInterpreterPath`) fails with `pathCannotResolve`, remember the absolute path that
  was tried.
- After priority 4 (auto-discovery), if auto-discovery returned an environment whose executable is that same path
  (compared with `path.resolve` + the existing `normalizePath`, case-insensitive on Windows), drop the
  `pathCannotResolve` error and log at verbose level. Otherwise behavior is unchanged.

`src/test/features/interpreterSelection.unit.test.ts` (+65 lines, suite
`Interpreter Selection - applyInitialEnvironmentSelection`):
- `should not warn when the locator cannot resolve defaultInterpreterPath but auto-discovery selects that interpreter (issue #1925)`:
  fails on upstream `main`, passes with the fix.
- `should still warn when defaultInterpreterPath cannot be resolved and auto-discovery selects a different interpreter`:
  guards against over-suppression; passes before and after.

Known limits (also stated in the PR body):
- Only covers the case where auto-discovery returns a concrete environment (the workspace venv, the reporter's case).
  When auto-discovery hands off to a manager without a concrete environment (for example, the system manager at
  global scope), the warning stays as before.
- It does not retry or defer priority 3 until the locator is ready (the reporter's other suggestion). That is a bigger
  design change; better to let maintainers decide.
- Comparison is on the exact executable path. If the configured path is `.venv/bin/python3` and the venv reports
  `.venv/bin/python`, the warning still appears (conservative).

## 4. What was run, and results

All on Linux (cloud container), Node from the container, after `npm ci`:

| Command | Result |
| --- | --- |
| New tests on upstream code (fix stashed): `npm run compile-tests` + `npx mocha --config=./build/.mocha.unittests.json --grep "1925\|different interpreter"` | 1 failing (the #1925 test: `showWarningMessage should not be called ...`), 1 passing |
| Same, with the fix | 2 passing |
| `npm run unittest` (full unit suite) | 3572 passing, 12 pending, 0 failing |
| `npm run lint` | clean |
| `npm run compile` (webpack) | compiled successfully |
| `npx prettier --check` on the 2 files | warnings, but all on pre-existing lines (upstream `main` has the same warnings); none on lines added here |

Not run:
- `npm run smoke-test`, `npm run e2e-test`, `npm run integration-test*`: they need to download VS Code and run with a
  display; not attempted in the container.
- No run on Windows or macOS.
- No manual reproduction in a real VS Code with a slow/timed-out PET. The fix is verified at unit level only.

## 5. PR title and body (final, English)

**Title:**

```
Don't warn about defaultInterpreterPath when auto-discovery selects it (#1925)
```

**Body:**

```markdown
Fixes #1925

## Problem

When the native locator (PET) is not ready yet, for example because its `configure` request timed out,
`nativeFinder.resolve()` fails for a valid `python.defaultInterpreterPath`. The priority chain records a
`pathCannotResolve` error and falls back to auto-discovery, which then selects the very same interpreter
(e.g. `${workspaceFolder}/.venv/bin/python`). The user still gets the warning
"Default interpreter path '...' could not be resolved", even though the configured interpreter is the one in use.

## Fix

In `resolvePriorityChainCore`, when priority 3 failed and auto-discovery returns an environment whose executable is
the configured path (compared with `path.resolve` + `normalizePath`, so it is case-insensitive on Windows), drop the
`pathCannotResolve` error and log it at verbose level. In every other case the warning is unchanged.

This only addresses the false-positive warning. It does not retry or defer the `defaultInterpreterPath` lookup until
the locator is ready, and it does not cover the case where auto-discovery delegates to a manager without a concrete
environment (e.g. the global scope). Happy to follow up if you'd prefer a different approach.

## Tests

Added two unit tests to `interpreterSelection.unit.test.ts`:
- the #1925 scenario (locator times out, auto-discovery selects the configured venv): fails on `main`, passes with this change;
- a guard that the warning is still shown when auto-discovery selects a different interpreter.

Ran locally on Linux: `npm run unittest` (3572 passing, 0 failing), `npm run lint`, `npm run compile`.
I did not run the smoke/e2e/integration suites.

_AI assistance: I used an AI coding assistant to help investigate and draft this change. I reviewed the code and tests and take responsibility for them._
```

## 6. Comment for the issue (post this first, then wait)

```markdown
Thanks for the detailed report. I can reproduce this at unit level: when `nativeFinder.resolve()` fails (e.g. the
locator's `configure` request times out), priority 3 records `pathCannotResolve`, and auto-discovery then selects the
same `.venv` interpreter, so the "could not be resolved" warning is a false positive.

I'd like to send a small PR that drops that warning only when auto-discovery ends up selecting the configured path,
leaving the warning as-is in every other case (no retry/defer logic). Would that approach be welcome, or would you
rather handle the locator-not-ready case differently?
```

## 7. Microsoft CLA (Paulo's step)

When the PR is opened, the `microsoft-github-policy-service` / CLA bot comments on it. If you have not signed the
Microsoft CLA before, follow the bot's link and sign it with the GitHub account `paulo-raoni` (it covers all Microsoft
repos, once). The PR cannot be merged until the CLA check is green.

## 8. Commands to open the PR from the fork

Check that the issue is still free and that no PR appeared:

```bash
gh issue view 1925 --repo microsoft/vscode-python-environments --comments
```

```bash
gh pr list --repo microsoft/vscode-python-environments --search "1925" --state all
```

Post the issue comment (save section 6 text to `comment-1925.md` first):

```bash
gh issue comment 1925 --repo microsoft/vscode-python-environments --body-file comment-1925.md
```

After a maintainer replies, check that the branch is still current with upstream:

```bash
git fetch https://github.com/microsoft/vscode-python-environments.git main
```

```bash
git log --oneline FETCH_HEAD..origin/fix/default-interpreter-false-warning
```

Open the PR (save the section 5 body to `pr-1925.md` first):

```bash
gh pr create --repo microsoft/vscode-python-environments --base main --head paulo-raoni:fix/default-interpreter-false-warning --title "Don't warn about defaultInterpreterPath when auto-discovery selects it (#1925)" --body-file pr-1925.md
```

Commit author on the fix branch is `paulo-raoni <paulo-raoni@users.noreply.github.com>`; no AI trailers.
