# Research: sources/rust/tests/debuginfo/constant-debug-locs.rs

## Purpose
This Rust source is a debuginfo test focused on constant values, prologue ordering, and debug locations. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `Struct`, `TupleStruct`, `Enum`
- Functions and entry points: `main`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `_constant`, `_struct`, `_tuple_struct`, `_variant1`, `_variant2`, `_variant3`, `_string`, `_vec`, `_nested`, `_unsafe_cell`, `CONSTANT`, `STRUCT`
- Feature/representation attributes: No unstable feature or representation attribute is central in this file.

## Control Flow
Execution initializes deterministic locals, reaches a `zzz`/breakpoint marker, and then debugger commands evaluate variables or step through statements. The tiny program shape isolates debuginfo behavior from unrelated runtime logic.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, disabled Rust GDB pretty-printers to inspect raw compiler debuginfo. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (0 markers), and debugger check lines. Active debugger surfaces: compile/stepping checks encoded in directives or comments.

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 52 lines; directive summary includes 0 GDB, 0 LLDB, and 0 CDB commands. Relevant gates/exclusions: compile-flags:-g.
