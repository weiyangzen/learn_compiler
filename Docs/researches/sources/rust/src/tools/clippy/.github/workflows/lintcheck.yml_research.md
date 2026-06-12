# Research: sources/rust/src/tools/clippy/.github/workflows/lintcheck.yml

## Purpose

This workflow compares Clippy lintcheck output between a pull request and its base branch. It detects lint diagnostic changes across the configured crate set and publishes a summary artifact.

## Important APIs and Data Structures

Jobs are `base`, `head`, and `diff`. They use `actions/cache`, `actions/upload-artifact`, `actions/download-artifact`, `lintcheck-logs/ci_crates_logs.json`, `summary.json`, `pr.txt`, and `CLIPPY_CONF_DIR`.

## Control Flow

The base job checks out the PR merge commit, switches to `HEAD^`, restores the PR's lintcheck code, builds or restores the binary, caches base JSON, and uploads it. The head job runs lintcheck on the PR and uploads JSON. The diff job restores the binary, downloads both artifacts, writes the PR number, emits a truncated diff to the step summary, and uploads full diff plus summary.

## Dependencies

It depends on GitHub Actions, Cargo, the `lintcheck` crate, actions cache/artifact services, shell brace expansion, and the lintcheck CI crate configuration.

## Integration Points

The output feeds `lintcheck_summary.yml`, which comments validated summary data on pull requests. The workflow provides reviewer visibility into changed lint output without blocking docs/tests-only changes due to path ignores.

## Risks

Base/head comparisons are sensitive to checkout shape and cache keys. The step summary is capped at 1 MiB, so full artifacts are needed for large diffs. Running PR lintcheck code on base is intentional but means tooling changes affect both sides.

## Test and Build Signals

Signals include successful lintcheck binary build/restore, produced base/head JSON artifacts, nonempty diff artifacts when diagnostics change, valid `summary.json`, and downstream comment creation.
