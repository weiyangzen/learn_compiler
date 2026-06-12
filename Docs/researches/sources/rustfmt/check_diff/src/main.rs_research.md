# Research: sources/rustfmt/check_diff/src/main.rs

## Purpose
Provides the `check_diff` executable that compares a rustfmt feature branch against rustfmt main over a curated set of Rust repositories.

## Important APIs/data structures
`CliInputs` is a `clap::Parser` struct for remote URL, feature branch, optional commit hash, Rust edition, style edition, rustfmt configs, and worker thread count. `REPOS` is the static repository corpus used for comparison.

## Control flow
`main` initializes tracing from `CHECK_DIFF_LOG`, parses CLI inputs, creates a temp directory, calls `compile_rustfmt`, clones all repositories in `REPOS`, runs `check_diff`, and returns success only when no formatting diffs were found.

## Dependencies
Depends on the local `check_diff` crate, `clap`, `tempfile`, and `tracing`. At runtime it indirectly depends on git, cargo, rustc, network access, and all cloned repositories being reachable.

## Integration points
This is the command-line frontend for the library in `check_diff/src/lib.rs`. Its `rustfmt_config` option is passed through to the formatter runners, and `worker_threads` controls the library's file-processing parallelism.

## Risks
The fixed `REPOS` list makes the command expensive and network-sensitive. Failure to clone individual comparison repositories is tolerated by the library, which can reduce coverage without failing the executable. Output uses logging, so meaningful diagnostics depend on the environment filter.

## Test/build signals
No direct test module is present in this file. Build validation comes from compiling the `check_diff` crate; functional coverage comes from the library tests and real invocations against live repositories.
