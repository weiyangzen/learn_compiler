# Research: sources/rust/src/tools/run-make-support/src/external_deps/c_cxx_compiler/gcc.rs

## Purpose
This module provides a GCC-specific command wrapper for tests that need direct GCC behavior instead of the generic `CC` wrapper.

## Important APIs/Data Structures
It defines `gcc() -> Gcc` and `Gcc`, a builder around `Command` with common helper methods. Methods mirror compiler operations such as inputs, output paths, and optimization/linking arguments.

## Control Flow
The constructor creates a command for `gcc` or the environment-selected GCC path if configured by the source. Builder calls append flags and then the common macro executes via `run`/`run_fail`.

## Dependencies
It depends on `Command` and the macro-generated common helpers, plus path handling from std.

## Integration Points
Tests that specifically require GCC syntax or behavior use this wrapper through `lib.rs` re-exports.

## Risks
It is less portable than `cc()` and should not be used when the configured C compiler may be non-GCC. Platform-specific flags can fail on Clang/MSVC-like tools.

## Test/Build Signals
Successful command execution through the wrapper is the main signal; failures include command diagnostics from `Command`.
