# Research: sources/rust/tests/debuginfo/function-arg-initialization.rs

## Purpose
This Rust source is a debuginfo test focused on function arguments, calls, names, and stepping. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `BigStruct`
- Functions and entry points: `immediate_args`, `non_immediate_args`, `binding`, `assignment`, `function_call`, `identifier`, `return_expr`, `arithmetic_expr`, `if_expr`, `while_expr`, `loop_expr`, `main`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `x`
- Feature/representation attributes: No unstable feature or representation attribute is central in this file.

## Control Flow
Execution calls the target function or method with deterministic arguments, stops inside the callee or near the call site, and debugger commands inspect arguments, receiver values, frame names, and prologue/stepping locations.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, LLDB command/check support, disabled Rust GDB pretty-printers to inspect raw compiler debuginfo, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (11 markers), and debugger check lines. Active debugger surfaces: GDB (44 commands), LLDB (44 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 331 lines; directive summary includes 44 GDB, 44 LLDB, and 0 CDB commands. Relevant gates/exclusions: ignore-lldb, compile-flags:-g, ignore-backends:gcc.
