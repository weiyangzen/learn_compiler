# Research: sources/rust-clippy/.github/workflows/lintcheck.yml

## Purpose
Runs Clippy lintcheck on PR base and head, then publishes a diff of lint output changes.

## Important APIs/data structures
Jobs are `base`, `head`, and `diff`. Artifacts include base/head `ci_crates_logs.json`, `full_diff.md`, `summary.json`, and `pr.txt`. Uses `CLIPPY_CONF_DIR="$PWD/lintcheck/ci-config"` and `lintcheck/ci_crates.toml`.

## Control flow
Base checks out the merge base while retaining PR lintcheck code, caches/builds lintcheck, caches base JSON, and uploads it. Head runs lintcheck on PR code. Diff restores lintcheck, downloads artifacts, writes a truncated summary to `$GITHUB_STEP_SUMMARY`, uploads full diff and machine-readable summary.

## Dependencies
Depends on GitHub Actions cache/artifact actions, Cargo, lintcheck crate, git history depth, and the lintcheck CI crate list.

## Integration points
Provides regression visibility for lint output changes without directly blocking on full human review of output.

## Risks
Base job intentionally mixes base code with PR lintcheck implementation, which is useful but can hide compatibility problems. Summary is truncated to GitHub's 1 MiB step summary limit.

## Test/build signals
Signals are successful base/head JSON generation, diff artifact upload, and readable step summary.
