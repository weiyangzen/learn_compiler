# Research: sources/rust/tests/debuginfo/destructured-local.rs

## Purpose
This Rust source is a debuginfo test focused on destructuring patterns and debug variable materialization. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `Struct`, `Univariant`, `TupleStruct`
- Functions and entry points: `main`, `zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `Struct`, `box`, `ee`, `Unit`
- Feature/representation attributes: `box_patterns`

## Control Flow
Execution creates nested scopes or pattern bindings, stops at one or more marked locations, and debugger commands inspect which names are visible at each stop. The important flow is the transition between blocks/arms/loops/closures where lexical scope metadata should appear or disappear.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, LLDB command/check support, disabled Rust GDB pretty-printers to inspect raw compiler debuginfo, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: GDB (44 commands), LLDB (44 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 321 lines; directive summary includes 44 GDB, 44 LLDB, and 0 CDB commands. Relevant gates/exclusions: compile-flags:-g, ignore-backends:gcc.
