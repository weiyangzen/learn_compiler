# Research: sources/rust/src/tools/tidy/src/main.rs

## Purpose

`main.rs` is the tidy binary entrypoint. It parses CLI arguments, constructs canonical repository paths, runs all tidy checks with bounded parallelism, and exits with a failure code if any checks report errors.

## Important APIs and Data Structures

Key APIs are `TidyArgParser::parse`, `TidyCtx::new`, the local `check!` macro, scoped threads, `VecDeque<ScopedJoinHandle>`, and `tidy_ctx.into_failed_checks`. The path variables define the root, `src`, `tests`, `library`, `compiler`, `librustdoc`, tools, and crash-test directories.

## Control Flow

`main` sets `RUSTC_BOOTSTRAP=1`, parses arguments, derives paths and flags, and creates a shared `TidyCtx`. Inside a scoped thread region, the `check!` macro drains finished handles, spawns each check with a descriptive thread name, and enforces the requested concurrency. Most checks run in parallel, but the feature check waits for prior handles and runs synchronously so its `CollectedFeatures` can feed `unstable_book`. After the scope, failures are sorted and printed before `process::exit(1)`, otherwise success is printed.

## Dependencies

The binary depends on the `tidy` library modules, `TidyArgParser`, diagnostics output helpers, standard environment/process/thread APIs, Cargo/npm paths from arguments, and the Rust repository layout.

## Integration Points

This file is the integration map for the tidy subsystem. It wires each check to its path arguments and controls ordering where outputs or filesystem side effects matter, such as `features` before `unstable_book` and `bins` only when filesystem support is available.

## Risks

Parallel execution means checks must not rely on mutable shared filesystem state unless explicitly ordered. `RUSTC_BOOTSTRAP` is set before threads are spawned; moving it later would be unsafe. A check that panics inside a thread aborts via `join().unwrap()` rather than recording a tidy diagnostic.

## Test and Build Signals

Primary signals are `./x.py test tidy`, direct tidy binary execution, and failure summaries listing failed check IDs. Thread names make concurrent failures easier to identify in logs.
