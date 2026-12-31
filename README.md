# PersonalANC-Android-CI

> **CI harness only — proprietary, not open source.** This public
> repository contains only GitHub Actions workflows that build and test
> a private project (PersonalANC-Android). It is public solely to run
> GitHub Actions. No application source code is in this repository,
> and nothing here is offered for reuse. See "License" below.

> 中文摘要：這是 PersonalANC-Android 的公開 CI 驗證工具（保留全部權利，非開源），
> 只含 workflow，不含應用源碼。公開僅為使用 GitHub Actions；
> build 只能由維護者手動觸發，不上傳任何 artifact，log 只印 pass/fail 與彙總數字。

## What this repository does

Each run checks out a chosen revision of the private source repository
with read-only access, verifies it on a GitHub-hosted runner, and
discards everything when the runner shuts down. It publishes no
releases and accepts no external contributions or support requests.

## Workflows

| Workflow (file) | Trigger | Purpose |
|---|---|---|
| Verify (`verify.yml`) | Manual only | Unit tests, coverage percentages, lint, debug + release builds, APK size check |
| Emulator smoke (`emulator.yml`) | Manual only | Install, launch, and instrumentation UI tests on several Android API levels |
| Full verification (`full.yml`) | Manual only | Verify + emulator matrix in one run |
| Docs check (`docs.yml`) | Manual only | Documentation links and consistency |
| Cache cleanup (`cache-cleanup.yml`) | Weekly schedule + manual | Trim the Actions cache (see below); never checks out the private source |

Build workflows have no `push` or `pull_request` trigger, so forks and
external pull requests never start a build. Manual dispatch requires
write access to this repository.

## How to run

1. Open the **Actions** tab of this repository.
2. Select a workflow (for example **Verify**).
3. Click **Run workflow**, enter the `ref` to verify — a branch, tag,
   or full 40-character commit SHA of the private source repository
   (default: `main`) — and confirm.

Only dispatch trusted refs, and prefer `main` or a commit SHA over a
descriptive branch name (the ref is visible in public run metadata).

## Cache and weekly cleanup

Cache entries in a public repository must be treated as public, so
only public content is cached: public dependency modules, the build
toolchain distribution, and emulator system images. Nothing derived
from the private source is cached.

The cache-cleanup workflow runs weekly (Sundays 04:23 UTC) and can
also be dispatched manually (`dry_run` defaults to `true`, which only
lists what would be deleted). It keeps the newest few entries per
cache group, targets at most 6 GiB total, and never checks out the
private source or runs project code.

## Artifacts and logs

- **Zero artifacts.** Nothing built from the private source is
  uploaded — no APKs, test reports, lint reports, or screenshots.
- **Minimal logs.** Build output is captured and never printed. Logs
  contain only `PASS`/`FAIL` lines, aggregate counts, percentages,
  durations, and failure-category counts — no source paths, class or
  test names, or raw log content. Diagnose a failure by reproducing
  it locally against the same ref.

## License

Copyright © 2026 911218sky. All Rights Reserved. See [LICENSE](LICENSE).

This repository is proprietary and is not open source. Public
visibility is solely to run GitHub Actions; viewing or forking on
GitHub under GitHub's Terms of Service does not grant any other
rights, and nothing here grants any rights to the application source
code, which is not included in this repository.
