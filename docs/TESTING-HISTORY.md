# Corporate Snakes and Ladders: testing history, 18 Oct to 17 Dec 2026

Last updated 17 Dec 2026.

## 1. Scope and sources

- **Product:** Corporate Snakes and Ladders, a company-event board game (repository `FChecklist/corporate-snakes-and-ladders`, default branch `master`, not archived).
- **Window:** 18 Oct 2026 to 17 Dec 2026. GitHub run dates are UTC dates. Registry dates are used as written.
- **Master note (source of truth for the group):** https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md (this game is in its section 6, "Games").
- **Registry:** `tests.csv` row 11 (snakes, unit, 27 Nov 2026). The full `tests.csv` was searched for this repository name on 17 Dec 2026.
- **Audit report cited by row 11:** `C:\ct\marketing-ledger\boss\AUDIT-snakes-20-2026-11-27.md`. The master note (section 21) records this file as not opened by the collation. Its content is not verified here.
- **CI source:** the GitHub Actions run list for this repository, collated on 17 Dec 2026. The run list was not re-fetched for this document.
- **Test commands:** section 6 lists them from `package.json` and `README.md`. No test was run to write this document.
- **Note on the code:** the README says the game logic is being rewritten from an older copy, and `docs/SPEC.md` is the truth.

## 2. Dated test and check runs

| Date (UTC) | Layer | What | Count or result | Commit | Source |
|---|---|---|---|---|---|
| 27 Nov 2026 | Unit (auditor run, one file) | `pay-via-console.test.ts` | 17 pass, 0 fail. Mutation check: 16 pass, 1 fail (mutant caught) | `4703850` (short SHA as in source) | `tests.csv` row 11; audit file cited above (not opened) |
| 2 Nov 2026 to 25 Nov 2026 | CI, layer `unverified` | Workflow `suite` (5 runs, all in window) | 5 success, 0 failure, 0 cancelled. Test-case count `unverified` | Latest: `bfbb28f7a185ff95912f96fe13a811e9675b7e26` | CI run list for this repo, workflow `suite` |
| 18 Oct 2026 to 17 Dec 2026 | Browser/UI, API, e2e, performance, security, live smoke | No registry row, no live check, no audit row | 0 rows | n/a | `tests.csv`, `audits.csv` (search on repository name, 17 Dec 2026) |

Notes:

- No run for this repository is dated after 25 Nov 2026 in the run list used here.
- The `suite` workflow file is not on `master`. The runs came from feature branches, so the layer each job covers is `unverified`.

## 3. CI run counts in window, per workflow

Six runs were fetched in total; five fall in the window.

| Workflow | In window | Success | Failure | Cancelled or skipped | Oldest to newest (UTC) |
|---|---|---|---|---|---|
| suite | 5 | 5 | 0 | 0 | 2 Nov 2026 to 25 Nov 2026 |

## 4. Latest run per workflow

| Workflow | Date and time (UTC) | Commit | Branch | Result | URL |
|---|---|---|---|---|---|
| suite | 25 Nov 2026 06:12 | `bfbb28f7a185ff95912f96fe13a811e9675b7e26` | `ci/snakes-6005eac` | success | https://github.com/FChecklist/corporate-snakes-and-ladders/actions/runs/45558929876 |

## 5. Known failures and flaky results

- **Known failures in window:** none recorded. All five `suite` runs succeeded.
- **Owner-named failures (master note, section 15):** none names this repository.
- **Flaky results:** none recorded in the registry or in the run list. GitHub re-run history is not exposed by the run list, so reruns are not counted.

## 6. How to run each suite (commands from the repository; not run for this document)

| Suite or check | Command | Source |
|---|---|---|
| All tests (packages, apps, control worker) | `bun test packages apps tools/control-worker` | `package.json` script `test` |
| Type check | `bun run typecheck` (runs `tsc --noEmit -p tsconfig.json`) | `package.json` script `typecheck` |
| Crowd simulation (snakes) | `bun test tools/sim2/snakes-crowd.test.ts --timeout 900000` (or `bun run sim`) | `package.json` script `sim` |
| UI scenario | `node tools/sim2/scenarios/ui/run.mjs` (or `bun run sim:ui`) | `package.json` script `sim:ui` |
| Local run | `bun run dev` (or `bun run zlocal`) | `package.json` scripts `dev`, `zlocal`; `docs/RUNNING.md` |

Other test files in the repository (for example under `tests/`) are not listed by any script in `package.json`. Their run commands are `unverified`. The README points to `docs/RUNNING.md` for running on a laptop.

## 7. Gaps and open owner steps

- **Never tested in this window (as far as the sources show):**
  - No live check of the deployed site is recorded for this repository.
  - Test coverage of the rewritten game logic is not recorded. The README says the rewrite is still in progress.
  - No real-device phone test is recorded.
  - No security (static analysis or penetration test), performance or load record exists. Master note, section 20, says none exists for any product.
  - The layer and test count of the `suite` job are `unverified`, because its workflow file is not on `master`.
- **Owner test steps still open (master note, section 19):** none names this repository. Items T1 to T5 belong to P09, P10 and P13. Items M1 to M7 are commercial. Items A1, A2 and A6 belong to other products.
- **Master note:** https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md
