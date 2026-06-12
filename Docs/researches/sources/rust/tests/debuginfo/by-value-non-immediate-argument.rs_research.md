# Research: sources/rust/tests/debuginfo/by-value-non-immediate-argument.rs

## Purpose
This Rust source is a debuginfo test focused on by-value argument ABI and debug location preservation. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `Struct`, `StructStruct`, `Newtype`, `Enum`
- Functions and entry points: `fun`, `fun_fun`, `tup`, `new_type`, `by_val_enum`, `main`, `zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: The scenario relies on expressions rather than many named locals.
- Feature/representation attributes: No unstable feature or representation attribute is central in this file.

## Control Flow
Execution calls the target function or method with deterministic arguments, stops inside the callee or near the call site, and debugger commands inspect arguments, receiver values, frame names, and prologue/stepping locations.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, LLDB command/check support, disabled Rust GDB pretty-printers to inspect raw compiler debuginfo. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (5 markers), and debugger check lines. Active debugger surfaces: GDB (13 commands), LLDB (13 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 123 lines; directive summary includes 13 GDB, 13 LLDB, and 0 CDB commands. Relevant gates/exclusions: ignore-lldb, min-gdb-version:13.0, compile-flags:-g, ignore-windows-gnu:#128973, ignore-aarch64-unknown-linux-gnu (gdb tries to read from 0x0; FIXME:#128973), ignore-powerpc64:#128973 on both -gnu and -musl.
