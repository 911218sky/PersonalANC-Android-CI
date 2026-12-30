# PersonalANC-KMP-CI

> **CI harness only — proprietary, not open source.** This public
> repository contains GitHub Actions workflows that build and test a
> private, proprietary project (PersonalANC-KMP). It is public solely to
> run GitHub Actions. The project source code is not in this repository,
> and nothing here is offered for reuse. See "License" below.

A public continuous-integration (CI) harness for the PersonalANC-KMP
project. This repository contains **only** the CI workflows and their
supporting documentation — no application source code. The application
source lives in a private repository; this harness checks it out at run
time, verifies it, and discards everything when the runner shuts down.
It publishes no releases and uploads no artifacts. External
contributions and support requests are not accepted.

> 中文摘要：這是 PersonalANC-KMP 的公開 CI harness（保留全部權利，非開源），只含 workflow 與文件，
> 不含應用源碼（源碼在私有倉庫）。公開僅為使用 GitHub Actions；build workflow 只能由維護者手動觸發，
> 唯一排程例外是 cache 清理（不拉私有源碼）；不接受 PR 觸發、不上傳任何 artifact、
> cache 只放公開依賴/工具鏈、log 只印 pass/fail、數量、百分比與失敗分類計數。

## What this is / is not

- **Is:** manually triggered verification (tests, lint, assemble,
  emulator smoke, docs check) of a private source revision, run on
  GitHub-hosted runners (`ubuntu-latest`).
- **Is not:** the product or library source, a reusable CI template, or
  an open-source project. There is nothing here to install or depend on.


## Workflows

All build workflows are started manually (`workflow_dispatch` only)
with a `ref` input naming the private source revision to verify.
There is no `push` or `pull_request` trigger: external pull requests
and forks never start a build run. `workflow_dispatch` requires write
access to this repository. The single exception is the cache-cleanup
workflow (weekly `schedule` plus manual dispatch): it never checks
out the private source, uses no deploy key, and runs no project code.

| Workflow (file) | Trigger | Purpose | Who can trigger | Typical duration |
|---|---|---|---|---|
| Verify (`verify.yml`) | `workflow_dispatch` (manual only) | Unit tests, coverage percentages, lint, debug + release assemble, APK size budget | Maintainers with write access | cold ~10-20 min, warm less (public-content cache, rule 4) |
| Emulator smoke (`emulator.yml`) | `workflow_dispatch` (manual only) | Install, launch, and instrumentation UI tests on a matrix of API levels (Pixel 6 profile) | Maintainers with write access | ~15-30 min |
| Full verification (`full.yml`) | `workflow_dispatch` (manual only) | Verify (incl. coverage) + emulator matrix in one run | Maintainers with write access | ~20-40 min |
| Docs check (`docs.yml`) | `workflow_dispatch` (manual only) | Documentation links and consistency (error category counts on failure) | Maintainers with write access | ~1-2 min |
| Cache cleanup (`cache-cleanup.yml`) | `schedule` weekly + `workflow_dispatch` (`dry_run` default true) | Trim Actions cache to the retention rules in rule 4; report latest system image revisions | Schedule / maintainers | ~1 min |

Inputs (all workflows):

| Input | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `ref` | string | yes | `main` | Branch, tag, or full 40-character commit SHA of the private source repository to verify (short SHAs fail checkout) |

Only dispatch trusted refs: the run executes the workflow version on
the selected ref, so the trust boundary is "people with write access",
not code review.

## How to run

Runs are started manually by a maintainer:

1. Open the **Actions** tab of this repository.
2. Select the **Verify** workflow.
3. Click **Run workflow**, enter the branch, tag, or full 40-character commit SHA of the
   private source repository to verify (default: `main`), and confirm.

There is no automatic trigger. Pushes and pull requests to this repository
never start a run.

## What it checks

Two jobs run in parallel:

- **Unit tests, coverage, lint, assemble** — runs the unit test suites,
  prints line/branch/instruction coverage as percentages only (a baseline
  with no pass/fail gate; a broken coverage setup still fails the job),
  runs Android lint, and assembles debug + release on JDK 17. Each APK is
  checked against a fixed size budget and printed as bytes plus a
  percentage of that budget. A failed Gradle step prints failure-category
  counts (see "Troubleshooting"), never the captured log itself.
- **Emulator smoke test** — a matrix over several Android API levels
  (including the minimum and target levels the app supports). Each leg
  builds the debug APK inside the same job, boots a headless emulator
  (Pixel-class device profile, KVM-accelerated), installs the APK, launches
  the main activity, verifies that the process stays alive with no
  app-related fatal crash signals (Java fatal, native signal, or ANR
  whose logcat window mentions this app's package; counts by category
  only) in logcat, and then runs the instrumentation UI tests on the
  same emulator. UI test results are printed as counts plus
  failure/skipped category counts only, and a run that executes zero
  UI tests fails instead of passing silently. The emulator is stopped
  by a final `always()` cleanup step so it stays up across steps.

## Security rules

Because this repository is public while the source it verifies is private,
the workflow follows strict rules. Please keep them intact in any change:

1. **Manual trigger only for builds** (`workflow_dispatch`). No
   `push`, `pull_request`, `pull_request_target`, or `workflow_run`
   triggers, so untrusted code or events can never cause the private
   source to be checked out, and no privileged workflow ever checks
   out untrusted code. The `ref` input is passed only as a
   checkout/concurrency parameter, never interpolated into a `run:`
   shell command. Single schedule exception: `cache-cleanup.yml`
   (weekly) never checks out the private source, uses no deploy key,
   and runs no project code. Note the platform limits: schedules run
   only from the default branch, and a public repository with 60 days
   of inactivity has its schedules disabled automatically; if that
   happens, cache falls back to GitHub's 7-day/LRU eviction and a
   maintainer re-enables the schedule in the Actions tab.
2. **Least-privilege token.** Build jobs: `permissions: contents:
   read`. The cache-cleanup job is the only write permission in the
   repository (`actions: write`, `contents: none`). Access to the
   private source repository comes only from a **read-only deploy key**
   stored as the `SOURCE_REPO_DEPLOY_KEY` Actions secret and passed solely
   to the checkout step (`persist-credentials: false`). The secret is never
   echoed, and no step uses shell tracing (`set -x`).
3. **Zero artifacts.** Nothing built from the private source is uploaded —
   no APKs, no test or lint reports, no screenshots. The emulator job
   rebuilds the APK itself instead of receiving it from another job.
4. **Public-content cache only; zero source-derived cache.** Cache
   entries in a public repository must be treated as public (fork pull
   requests can read default-branch cache), so only three public
   contents are cached, via narrow `actions/cache/restore` + `save`
   paths: public dependency modules (`~/.gradle/caches/modules-2`),
   the Gradle distribution (`~/.gradle/wrapper/dists`), and the Google
   system image directories for API 26/36
   (`~/ci-cache/android/system-images/...`). Forbidden: Gradle build
   cache, compiled classes/scripts, transforms, configuration cache,
   the whole `~/.gradle`, AVD/snapshot/userdata, credentials, and any
   private path. There is still no `cache:` on the JDK setup step and
   no `setup-gradle` cache (both persist source derivatives), and
   every Gradle invocation keeps `--no-build-cache`. Each key has a
   single writer job per run (verify job, or the API 36 leg in the
   emulator-only workflow; each system-image leg writes its own
   tuple); other jobs are restore-only. Saves happen only after a
   successful assemble, only on cache miss, and only from the default
   branch. Retention is enforced by the weekly cleanup workflow:
   deps newest 2, wrapper newest 1, each system-image tuple newest 1,
   steady-state target at most 6 GiB (GitHub's per-repository limit
   is 10 GB with 7-day/LRU eviction). If the private project ever
   gains a private-repository dependency, the deps cache must be
   disabled entirely. Keys carry the `panc-v1-` prefix; bump it to
   invalidate everything at once if contamination is ever suspected.
5. **Minimal logs.** Gradle output is captured to a temp file and never
   printed. Logs contain only `PASS`/`FAIL` lines, aggregate test counts
   (parsed from the JUnit XML reports), coverage and APK-budget
   percentages, step durations, and failure-category counts — no class
   names, test names, source paths, matched log lines, or logcat content.
   The cache actions themselves print their key (prefix + OS/arch +
   hash + API/revision) and archive size; that is counts/hash metadata
   only. The cleanup workflow prints truncated key hashes and sizes.
6. **Pinned, official actions only.** Every third-party action is pinned
   to a full commit SHA (never a floating tag) and comes from GitHub's
   official `actions` organisation. Everything else — including emulator
   setup — is plain shell with `sdkmanager`, so no third-party code runs
   on a runner whose workspace contains private source.

   | Action | Pinned SHA | Source |
   | --- | --- | --- |
   | `actions/checkout` (v7.0.1) | `3d3c42e5aac5ba805825da76410c181273ba90b1` | github.com/actions/checkout |
   | `actions/setup-java` (v6.3.0) | `d1374f8ac74474200d16ef8ecee22c7ae7a51880` | github.com/actions/setup-java |
   | `actions/cache` restore/save (v6.1.0) | `55cc8345863c7cc4c66a329aec7e433d2d1c52a9` | github.com/actions/cache |

   To update a pin, resolve the new tag to a commit SHA from the official
   repository (for example via the GitHub API `git/ref/tags/<tag>`
   endpoint, dereferencing annotated tags) and update both the workflow
   and this table in the same commit.
7. **Git LFS: documentation PDFs only, checkout skips LFS.** The
   private repository tracks its SDK documentation PDFs with Git LFS
   (`*.pdf filter=lfs` in `.gitattributes`); no build input is an LFS
   file. Every checkout step (five in total) therefore sets
   `lfs: false` on purpose: builds and the docs check never read the
   PDFs, and skipping LFS keeps checkout fast and credential-free.
   Build jobs run a pointer-file sanity check over `libs/` (counts
   only) so an LFS adoption for a build binary fails with a named
   category instead of an opaque build error. Flip condition: if a
   build input ever becomes an LFS file, flip all five checkouts to
   `lfs: true` in the same change set and verify with a manual run
   that the read-only deploy key can authenticate to the LFS endpoint
   before treating the change as done.

## Maintainer setup

One-time setup for the repository owner:

1. Create a dedicated SSH key pair for CI.
2. Add the **public** key to the private source repository as a deploy key
   with **read-only** access (do not grant write access).
3. Store the **private** key in this repository as an Actions secret named
   `SOURCE_REPO_DEPLOY_KEY`.
4. Never commit either key to any repository, and rotate the pair if it is
   ever exposed.

## Troubleshooting

Public logs intentionally show only `PASS`/`FAIL`, so diagnose failures by
reproducing them locally against the same ref:

- **Unit tests fail** — run the unit test tasks locally; the summary line
  in the CI log tells you how many tests ran and how many failed.
- **Lint fails** — lint runs with the project's own configuration (or the
  Android defaults where none is specified) and a lint failure fails the
  job. Run the lint task locally and open the generated HTML report to see
  the findings; the report is never uploaded from CI. If a finding is a
  false positive, fix it or adjust the lint configuration in the source
  repository rather than weakening this workflow.
- **Assemble fails** — run the debug and release assembly tasks locally
  with JDK 17; CI uses the Temurin distribution.
- **Emulator leg fails** — check whether the failure is at boot, install,
  process-alive, the fatal-signal count, or the UI tests; each stage
  prints its own line. The fatal line splits total vs app-related by
  category; only app-related signals fail the check. A process that
  dies immediately after launch, or a non-zero app-related fatal
  count, usually reproduces on a local emulator at the same API
  level. `ui tests: FAIL (zero tests executed)` means the
  instrumentation suite produced no results at all (for example a missing
  or renamed test source set), not that tests ran and failed. The
  `ui failure categories:` / `ui skipped categories:` lines classify
  the JUnit XML messages in-memory (assertion, node-not-found,
  timeout, assumption, ...) without printing names or messages.
- **Cache always misses** — check that the run was dispatched from
  the default branch (saves are default-branch only), that build
  scripts/catalog did not just change (the deps key hashes them), and
  whether more than 7 days passed since the last run (GitHub evicts
  unused entries; the next run is cold and re-warms). Cache totals
  and retention actions are in the weekly cleanup log. System image
  revision pins live in the `SYSIMG_REVISION` env of `emulator.yml`
  and `full.yml` (keep both in sync); the cleanup workflow prints the
  latest available revisions each week.
- **Coverage fails** — `coverage: FAIL (task)` means the coverage report
  task itself failed (see the `diag:` lines); `coverage: FAIL
  (reports=<n>)` means the expected single XML report was not produced.
  The percentages themselves never fail the job: there is no coverage
  gate yet, only a printed baseline.
- **APK budget fails** — each APK line shows bytes and percentage of its
  budget; `FAIL (missing)` means the expected APK was not produced.
- **Docs check fails** — the log prints error counts per category
  (`docs errors [<category>]: <n>`) and nothing else; reproduce locally
  to see the individual findings.
- **Binary sanity fails** — `binary sanity: FAIL (lfs-pointer)` means
  checkout produced Git LFS pointer files instead of real binaries in
  `libs/`: a build binary became an LFS file without flipping the
  checkouts to `lfs: true` (see Security rule 7).

### Failure categories (`diag:` lines)

When a Gradle step fails, the log prints one `diag: category=<name>
matches=<n>` line per matched category — counts only, never the matched
lines. Use the category to decide where to reproduce locally:

| Category | Likely area |
|---|---|
| `dependency-resolution` | A dependency could not be resolved, downloaded, or found |
| `rate-limited` | A repository returned HTTP 429; usually transient, re-run |
| `kotlin-compile` | Kotlin compilation errors |
| `java-compile` | Java compilation errors |
| `resource-link` | Android resource linking (AAPT) |
| `manifest-merger` | Android manifest merge conflict |
| `duplicate-class` | The same class from two libraries |
| `lint` | Android lint findings |
| `unit-test` | Unit tests failed |
| `missing-file` | A required file does not exist |
| `lfs-pointer` | Git LFS pointer files instead of real binaries (rule 7) |
| `oom` | Out of memory on the runner |
| `no-device` | No emulator/device connected for instrumentation tests |
| `sdk-license` | Android SDK component or licence problem |
| `unknown` | No known pattern matched; reproduce locally, then consider adding a category |

## License

Copyright © 2026 911218sky. All Rights Reserved. See [LICENSE](LICENSE).

This repository is proprietary and is not open source. No license is
granted to use, copy, modify, merge, publish, distribute, sublicense, or
sell any part of it — workflows, scripts, documentation, or CI outputs —
in whole or in part, without prior written permission. Public
visibility is solely to run GitHub Actions; viewing or forking on
GitHub under GitHub's Terms of Service does not grant any other rights.
Nothing here grants any rights to the application source code, which is
not included in this repository.

> Never enable `ACTIONS_STEP_DEBUG` / `ACTIONS_RUNNER_DEBUG` on this
> repository: debug logging can expose environment details in public logs.
> Trigger runs with a commit SHA or `main` only, never a descriptive
> branch name (the ref is visible in public run metadata).
