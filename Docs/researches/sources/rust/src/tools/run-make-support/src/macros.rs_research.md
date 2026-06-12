# Research: sources/rust/src/tools/run-make-support/src/macros.rs

## Purpose
This module defines macros that generate common builder methods for command-wrapper structs.

## Important APIs/Data Structures
The main exported macro is `impl_common_helpers!`. It assumes a wrapper has a `cmd: Command` field and can optionally run a pre-execution hook before delegating to the underlying command.

## Control Flow
The macro generates generic `arg`/`args`, environment manipulation, stdin/stdout/stderr, context, inspection, current directory, and `run`/`run_fail`/`run_unchecked` methods. Optional hook syntax lets wrappers such as `Rustc` and `Rustdoc` append stored targets immediately before execution.

## Dependencies
It depends on the `Command`/`CompletedProcess` API shape and std types referenced by generated methods.

## Integration Points
Most external tool wrappers use this macro to expose a uniform fluent API without duplicating boilerplate.

## Risks
Macro changes affect many wrappers at once. Pre-execution hooks must be idempotent enough for single execution and must not append duplicated state in unexpected ways.

## Test/Build Signals
Compilation of all wrapper modules validates macro expansion. Runtime behavior is validated by downstream tests using generated methods.
