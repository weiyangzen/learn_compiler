# Research: sources/rust/src/tools/rust-analyzer/.github/workflows/ci.yaml

## Purpose
This is rust-analyzer's primary pull request and merge-group CI workflow.

## Important APIs/Data Structures
It defines global Rust env flags, concurrency cancellation, a path-filter `changes` job, Rust test/check jobs, TypeScript editor jobs, typo checking, a `conclusion` aggregation job, and a cancellation job for matrix failures.

## Control Flow
On PR or merge group, the workflow filters TypeScript changes, runs proc-macro tests with pinned rustc, cross-platform Rust nextest/codegen/machete checks, analysis-stats, rustfmt, clippy, Miri, cross-target checks, conditional VS Code TypeScript tests, typos, and then validates all needed jobs in `conclusion`.

## Dependencies
It depends on GitHub-hosted Linux/Windows/macOS runners, Rust stable/nightly/pinned toolchains, nextest, cargo-machete, Miri, Node 22, npm, xvfb, typos, jq, curl, and several pinned GitHub actions.

## Integration Points
It gates rust-analyzer PRs and merge queues. It also uses `.github/rust.json` problem matcher and `.typos.toml`.

## Risks
The `conclusion` job must be updated whenever jobs are added, as noted in the file. Many jobs are gated to `rust-lang/rust-analyzer`, so mirrored repositories may skip substantial checks. The cancellation job uses GitHub API cancellation if the Rust matrix fails.

## Test/Build Signals
Successful CI requires all dependency jobs to finish success or skipped and the `conclusion` jq check to pass. TypeScript checks only run when editor paths change.
