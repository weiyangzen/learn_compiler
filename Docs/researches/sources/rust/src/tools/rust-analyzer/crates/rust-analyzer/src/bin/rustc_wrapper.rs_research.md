# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/bin/rustc_wrapper.rs

## Purpose
This file implements rust-analyzer's self-hosted `RUSTC_WRAPPER` behavior. It skips ordinary `cargo check` rustc invocations while still allowing build scripts and non-check invocations to run real rustc.

## Important APIs/Data Structures
`main` extracts the real rustc executable from argv and passes remaining arguments to `run_rustc_skipping_cargo_checking`. That helper detects cargo-check metadata-only rustc calls. `run_rustc` spawns the real compiler with inherited stdio and converts the exit status into `ExitCode`.

## Control Flow
If `CARGO_CFG_TARGET_ARCH` is absent and the args contain an `--emit=` value with `metadata` but not `link`, the wrapper exits successfully without invoking rustc. Otherwise it delegates to the real rustc executable and waits for completion.

## Dependencies
It uses only standard library process, I/O, and argument handling APIs.

## Integration Points
`main.rs` invokes this module when `RA_RUSTC_WRAPPER` is set. The behavior is used during initial cargo checks to avoid checking the whole target project while still building proc macros and build scripts.

## Risks
The cargo-check detection is heuristic and based on rustc command-line arguments. Changes in Cargo or rustc invocation style could cause false skips or unnecessary compilations. Argument extraction uses `unwrap`, assuming Cargo always passes the wrapper path and rustc executable.

## Test/Build Signals
There are no local tests in this file. Operational signals are reduced initial-check workload and successful proc-macro/build-script compilation when rust-analyzer configures itself as `RUSTC_WRAPPER`.
