# Research: sources/rust-clippy/.github/workflows/clippy_pr.yml

## Purpose
Defines the main Clippy pull-request CI workflow.

## Important APIs/data structures
Sets `RUST_BACKTRACE`, `CARGO_TARGET_DIR`, `NO_FMT_TEST`, `CARGO_INCREMENTAL=0`, and `RUSTFLAGS=-D warnings`. The `base` job builds tests with `internal` feature and runs workspace/subcrate tests plus `.github/driver.sh`.

## Control flow
On PRs, the workflow cancels older runs for the same PR, checks out code, ensures toolchain availability, builds, tests core and subcrates, runs driver checks, then a conclusion job validates success for merge queue compatibility.

## Dependencies
Depends on GitHub Actions, Cargo, rustup, the repository's toolchain configuration, and `jq` in the conclusion job.

## Integration points
Primary PR quality gate before merge queue. It overlaps with merge-queue base testing but runs on a single Ubuntu host.

## Risks
Workflow comments require syncing changes with `clippy_mq.yml`; divergence can let PRs pass checks that fail later in the queue.

## Test/build signals
Successful build, cargo tests, subcrate tests, driver script, and conclusion job indicate PR readiness.
