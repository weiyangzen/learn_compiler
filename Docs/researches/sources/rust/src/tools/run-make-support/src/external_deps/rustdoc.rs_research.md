# Research: sources/rust/src/tools/run-make-support/src/external_deps/rustdoc.rs

## Purpose
This module wraps rustdoc invocations for run-make tests with optional default target configuration and host compiler runtime setup.

## Important APIs/Data Structures
Public constructors are `rustdoc()` and `bare_rustdoc()`. `Rustdoc` embeds `Command` and stores an optional target appended at execution via the common macro. Builder methods include `extern_`, `input`, `out_dir`, and additional rustdoc argument helpers.

## Control Flow
`setup_common` reads `RUSTDOC`, constructs a command, and calls `set_host_compiler_dylib_path`. `rustdoc()` defaults target to `TARGET`; `bare_rustdoc()` leaves target unset. Builder methods append rustdoc flags before execution.

## Dependencies
It depends on `Command`, `env_var`, `target`, `set_host_compiler_dylib_path`, std path APIs, and `impl_common_helpers!`.

## Integration Points
Rustdoc run-make tests use this wrapper to generate docs under controlled target and library-path settings. `lib.rs` re-exports `Rustdoc`, `rustdoc`, and `bare_rustdoc`.

## Risks
The target injection relies on macro pre-run hooks. External crate names are validated for whitespace/path separators, but other invalid rustdoc combinations are left to rustdoc.

## Test/Build Signals
Successful rustdoc command runs and generated documentation outputs are the primary signals. Missing `RUSTDOC` panics.
