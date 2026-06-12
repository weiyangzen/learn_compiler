# Research: sources/rust/src/tools/clippy/.github/workflows/clippy_dev.yml

## Purpose

This workflow tests Clippy developer tooling. It builds `clippy_dev`, checks generated lint metadata and formatting, and verifies that `cargo dev new_lint` can scaffold early and late lints.

## Important APIs and Data Structures

The workflow runs on `merge_group` and `pull_request`. It sets `RUST_BACKTRACE`, `CARGO_INCREMENTAL`, and `RUSTFLAGS`, then uses `cargo build`, `cargo dev update_lints --check`, `cargo dev fmt --check`, generated lint commands, `cargo check`, and a conclusion job with `jq`.

## Control Flow

The job checks out the repository, builds the dev tool from `clippy_dev`, runs generation and formatting checks, creates two temporary lints, checks the project, and resets the generated changes. The conclusion job validates the main job result.

## Dependencies

It depends on GitHub Actions, Cargo, the repository toolchain, `clippy_dev`, `git`, and `jq`. It assumes checkout credentials are not persisted for security.

## Integration Points

This workflow guards the tooling used to update lint declarations, format Clippy-specific generated regions, and scaffold new lints. It complements broader Clippy test workflows.

## Risks

Generated lint scaffolding edits many files and relies on `git reset --hard HEAD` inside CI. Tooling changes can fail this workflow even when core lints compile. `RUSTFLAGS=-D warnings` makes warnings hard failures.

## Test and Build Signals

Signals include successful `clippy_dev` build, clean `update_lints --check`, clean `fmt --check`, successful new-lint scaffolding for early and late passes, and a passing conclusion job.
