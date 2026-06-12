# Research: sources/rust/tests/debuginfo/coroutine-closure.rs

## Purpose
This Rust source is a debuginfo test focused on closure lowering, captures, and debugger visibility. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: The file mainly uses primitive/local values without declaring named composite types.
- Functions and entry points: `main`, `_zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `x`, `y`, `closure`
- Feature/representation attributes: `async_closure`, `inline(never)`

## Control Flow
Execution constructs and drives coroutine-like state so suspension points expose lowered locals and variants to the debugger. Breakpoints and stepping commands validate that state-machine lowering preserves source-level names and locations.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, CDB/Windows debugger command/check support. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: CDB (2 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 31 lines; directive summary includes 0 GDB, 0 LLDB, and 2 CDB commands. Relevant gates/exclusions: only-cdb, compile-flags:-g.
