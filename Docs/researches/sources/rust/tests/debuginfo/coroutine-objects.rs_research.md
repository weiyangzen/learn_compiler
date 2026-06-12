# Research: sources/rust/tests/debuginfo/coroutine-objects.rs

## Purpose
This Rust source is a debuginfo test focused on coroutine/generator lowering and suspend-state locals. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: The file mainly uses primitive/local values without declaring named composite types.
- Functions and entry points: `main`, `_zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `a`, `b`, `c`, `d`
- Feature/representation attributes: `coroutines`, `coroutine_trait`, `stmt_expr_attributes`, `inline(never)`

## Control Flow
Execution constructs and drives coroutine-like state so suspension points expose lowered locals and variants to the debugger. Breakpoints and stepping commands validate that state-machine lowering preserves source-level names and locations.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, LLDB command/check support, CDB/Windows debugger command/check support, disabled Rust GDB pretty-printers to inspect raw compiler debuginfo, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (4 markers), and debugger check lines. Active debugger surfaces: GDB (8 commands), LLDB (2 commands), CDB (8 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 92 lines; directive summary includes 8 GDB, 2 LLDB, and 8 CDB commands. Relevant gates/exclusions: ignore-lldb, compile-flags:-g, ignore-backends:gcc.
