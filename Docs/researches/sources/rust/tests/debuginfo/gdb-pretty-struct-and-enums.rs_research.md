# Research: sources/rust/tests/debuginfo/gdb-pretty-struct-and-enums.rs

## Purpose
This Rust source is a debuginfo test focused on enum layout, discriminants, and pretty-printing. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `RegularStruct`, `EmptyStruct`, `CStyleEnum`
- Functions and entry points: `main`, `zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `regular_struct`, `empty_struct`, `c_style_enum1`, `c_style_enum2`, `c_style_enum3`
- Feature/representation attributes: No unstable feature or representation attribute is central in this file.

## Control Flow
Execution initializes deterministic locals, reaches a `zzz`/breakpoint marker, and then debugger commands evaluate variables or step through statements. The tiny program shape isolates debuginfo behavior from unrelated runtime logic.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: GDB (6 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 58 lines; directive summary includes 6 GDB, 0 LLDB, and 0 CDB commands. Relevant gates/exclusions: ignore-lldb, ignore-android:FIXME(#10381), compile-flags:-g, ignore-backends:gcc.
