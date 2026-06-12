# Research: sources/rust-clippy/.github/workflows/clippy_dev.yml

## Purpose
Runs CI for the `clippy_dev` developer tooling.

## Important APIs/data structures
Sets `RUST_BACKTRACE`, `CARGO_INCREMENTAL=0`, and `RUSTFLAGS=-D warnings`. Jobs build `clippy_dev`, run `cargo dev update_lints --check`, `cargo dev fmt --check`, and test `cargo dev new_lint`.

## Control flow
On PR or merge-group events, the workflow checks out code, builds tooling, runs update/format checks, creates early and late lint skeletons, verifies `cargo check`, then resets generated changes. A conclusion job validates dependency status.

## Dependencies
Depends on GitHub Actions, Cargo, the active toolchain, `cargo dev` alias/binary, and git.

## Integration points
Protects lint metadata generation, formatting automation, and new-lint scaffolding workflows used by Clippy contributors.

## Risks
`git reset --hard HEAD` is safe in ephemeral CI but destructive if copied locally. New lint scaffolding may require RUSTFLAGS exceptions as imports shift.

## Test/build signals
Successful build, update_lints check, fmt check, new_lint smoke test, and conclusion job indicate developer tooling health.
