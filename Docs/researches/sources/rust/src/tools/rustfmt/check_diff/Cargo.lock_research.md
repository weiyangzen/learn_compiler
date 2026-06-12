# Research: sources/rust/src/tools/rustfmt/check_diff/Cargo.lock

## Purpose
This generated lockfile pins the standalone dependency graph for the `check_diff` crate, which can be built and tested independently from the main rustfmt package.

## Important APIs/Data Structures
The lockfile uses Cargo lockfile version 4 with package tables. The root package is `check_diff`; major dependencies include `clap`, `tracing`, `tracing-subscriber`, `tempfile`, `walkdir`, `diffy`, `crossbeam-channel`, `ignore`, and `toml`.

## Control Flow
Cargo consumes the file during `check_diff` builds. It resolves the command-line, logging, filesystem traversal, diff generation, concurrency, gitignore, TOML, and tempdir crates used by the harness.

## Dependencies
The dependency graph is narrower than root rustfmt and focused on repository cloning, binary comparison, parallel file scanning, and CLI operation.

## Integration Points
`ci/build_and_test.sh` changes into `check_diff` and runs `cargo build --locked` and `cargo test`, making this file authoritative for that nested build.

## Risks
If this lockfile drifts from `check_diff/Cargo.toml`, locked CI builds fail. Since it duplicates some dependency families from the root lockfile, versions can diverge between nested and root builds.

## Test/Build Signals
Run `cd sources/rust/src/tools/rustfmt/check_diff && cargo build --locked && cargo test` to verify the lockfile and crate graph.
