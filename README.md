# PersonalANC-KMP-CI

A public continuous-integration (CI) harness for the PersonalANC-KMP
project. This repository contains **only** the CI workflow and its supporting
documentation — no application source code. The application source lives in a
private repository; this harness checks it out at run time, verifies it, and
discards everything when the runner shuts down.

> 中文摘要：這是 PersonalANC-KMP 的公開的 CI harness（保留全部權利，非開源），只含 workflow 與文件，
> 不含應用源碼（源碼在私有倉庫）。只能由維護者手動觸發；不接受 PR 觸發、
> 不上傳任何 artifact、log 只印 pass/fail 與測試數量。


## Workflows

All workflows are started manually (`workflow_dispatch`) with a `ref`
input naming the private source revision to verify. Nothing runs on push
or pull request events.

| Workflow | Purpose | Typical duration |
|---|---|---|
| Verify | Unit tests, lint, debug + release assemble | ~10-20 min (cold, no cache) |
| Emulator smoke | Install and launch on a matrix of API levels (Pixel 6 profile) | ~15-30 min |
| Full verification | Verify + emulator matrix in one run | ~20-40 min |
| Docs check | Documentation links and consistency | ~1-2 min |

## How to run

Runs are started manually by a maintainer:

1. Open the **Actions** tab of this repository.
2. Select the **Verify** workflow.
3. Click **Run workflow**, enter the branch, tag, or commit SHA of the
   private source repository to verify (default: `main`), and confirm.

There is no automatic trigger. Pushes and pull requests to this repository
never start a run.

## What it checks

Two jobs run in parallel:

- **Unit tests, lint, assemble** — runs the unit test suites, Android lint,
  and debug + release assembly on JDK 17.
- **Emulator smoke test** — a matrix over several Android API levels
  (including the minimum and target levels the app supports). Each leg
  builds the debug APK inside the same job, boots a headless emulator
  (Pixel-class device profile, KVM-accelerated), installs the APK, launches
  the main activity, and verifies that the process stays alive with no
  fatal exceptions in logcat.

## Security rules

Because this repository is public while the source it verifies is private,
the workflow follows strict rules. Please keep them intact in any change:

1. **Manual trigger only** (`workflow_dispatch`). No `push` or
   `pull_request` triggers, so untrusted code or events can never cause the
   private source to be checked out.
2. **Least-privilege token.** `permissions: contents: read`. Access to the
   private source repository comes only from a **read-only deploy key**
   stored as the `SOURCE_REPO_DEPLOY_KEY` Actions secret and passed solely
   to the checkout step (`persist-credentials: false`). The secret is never
   echoed, and no step uses shell tracing (`set -x`).
3. **Zero artifacts.** Nothing built from the private source is uploaded —
   no APKs, no test or lint reports, no screenshots. The emulator job
   rebuilds the APK itself instead of receiving it from another job.
4. **Zero source-derived cache.** Dependency/build caching is disabled
   (no `cache:` on the JDK setup step), so no private-source derivatives
   persist in this public repository's cache. Runs are slower; that is the
   accepted trade-off.
5. **Minimal logs.** Gradle output is captured to a temp file and never
   printed. Logs contain only `PASS`/`FAIL` lines and aggregate test
   counts (parsed from the JUnit XML reports) — no class names, test
   names, source paths, or logcat content.
6. **Pinned, official actions only.** Every third-party action is pinned
   to a full commit SHA (never a floating tag) and comes from GitHub's
   official `actions` organisation. Everything else — including emulator
   setup — is plain shell with `sdkmanager`, so no third-party code runs
   on a runner whose workspace contains private source.

   | Action | Pinned SHA | Source |
   | --- | --- | --- |
   | `actions/checkout` (v7.0.1) | `3d3c42e5aac5ba805825da76410c181273ba90b1` | github.com/actions/checkout |
   | `actions/setup-java` (v6.3.0) | `d1374f8ac74474200d16ef8ecee22c7ae7a51880` | github.com/actions/setup-java |

   To update a pin, resolve the new tag to a commit SHA from the official
   repository (for example via the GitHub API `git/ref/tags/<tag>`
   endpoint, dereferencing annotated tags) and update both the workflow
   and this table in the same commit.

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
  process-alive, or the fatal-exception count; each stage prints its own
  line. A process that dies immediately after launch, or a non-zero fatal
  count, usually reproduces on a local emulator at the same API level.

## License

Copyright (c) 2026 911218sky. All rights reserved — see [LICENSE](LICENSE).
This repository is published for viewing only; no permission is granted to
use, copy, modify, or distribute its contents, and nothing here grants any
rights to the application source code,
which is not included here.

> Never enable `ACTIONS_STEP_DEBUG` / `ACTIONS_RUNNER_DEBUG` on this
> repository: debug logging can expose environment details in public logs.
> Trigger runs with a commit SHA or `main` only, never a descriptive
> branch name (the ref is visible in public run metadata).
