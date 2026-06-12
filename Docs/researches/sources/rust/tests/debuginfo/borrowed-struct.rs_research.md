# Research: sources/rust/tests/debuginfo/borrowed-struct.rs

## Purpose
This Rust source is a debuginfo test focused on borrowed references and debugger dereferencing. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `SomeStruct`
- Functions and entry points: `main`, `zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `stack_val`, `stack_val_ref`, `stack_val_interior_ref_1`, `stack_val_interior_ref_2`, `ref_to_unnamed`, `unique_val`, `unique_val_ref`, `unique_val_interior_ref_1`, `unique_val_interior_ref_2`
- Feature/representation attributes: No unstable feature or representation attribute is central in this file.

## Control Flow
Execution initializes deterministic locals, reaches a `zzz`/breakpoint marker, and then debugger commands evaluate variables or step through statements. The tiny program shape isolates debuginfo behavior from unrelated runtime logic.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, LLDB command/check support, disabled Rust GDB pretty-printers to inspect raw compiler debuginfo, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: GDB (8 commands), LLDB (8 commands).

## Risks
The main risks are layout and indirection assumptions. Pointer/reference rendering, packed-field access, ownership lowering, and target pointer width can change debugger output even when source semantics are unchanged.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 79 lines; directive summary includes 8 GDB, 8 LLDB, and 0 CDB commands. Relevant gates/exclusions: compile-flags:-g, ignore-backends:gcc.
