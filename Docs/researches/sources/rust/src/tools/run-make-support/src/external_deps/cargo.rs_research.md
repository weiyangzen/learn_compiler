# Research: sources/rust/src/tools/run-make-support/src/external_deps/cargo.rs

## Purpose
This module constructs Cargo command invocations for run-make tests.

## Important APIs/Data Structures
The public API is `cargo() -> Command`, which reads the `CARGO` environment variable and returns a `Command` wrapper.

## Control Flow
The function retrieves the Cargo path with `env_var`, constructs `Command::new`, and returns it for caller customization and execution.

## Dependencies
It depends on `crate::command::Command` and `crate::env::env_var`.

## Integration Points
Run-make tests that need nested Cargo builds use this helper to honor compiletest's configured Cargo path and command semantics.

## Risks
No default flags are applied; callers must set working directory and arguments correctly. Missing `CARGO` panics.

## Test/Build Signals
Downstream tests validate this by successfully running Cargo operations through the wrapper.
