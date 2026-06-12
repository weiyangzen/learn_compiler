# Research: sources/rust/tests/debuginfo/function-call.rs

## Purpose
This Rust source is a debuginfo test focused on function arguments, calls, names, and stepping. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `RegularStruct`
- Functions and entry points: `get_x`, `main`, `fun`, `zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `_`, `r`
- Feature/representation attributes: No unstable feature or representation attribute is central in this file.

## Control Flow
Execution calls the target function or method with deterministic arguments, stops inside the callee or near the call site, and debugger commands inspect arguments, receiver values, frame names, and prologue/stepping locations.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: GDB (4 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 44 lines; directive summary includes 4 GDB, 0 LLDB, and 0 CDB commands. Relevant gates/exclusions: min-gdb-version:10.1, compile-flags:-g, ignore-backends:gcc.
