# Research: sources/rust/tests/debuginfo/macro-stepping.rs

## Purpose
This Rust source is a debuginfo test focused on macro expansion stepping and line mapping. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: The file mainly uses primitive/local values without declaring named composite types.
- Functions and entry points: `main`, `zzz`, `opaque`
- Macros under test: `foo`, `foo2`
- Notable locals/constants: `a`, `b`, `c`, `x`
- Feature/representation attributes: `collapse_debuginfo(yes)`

## Control Flow
Execution initializes deterministic locals, reaches a `zzz`/breakpoint marker, and then debugger commands evaluate variables or step through statements. The tiny program shape isolates debuginfo behavior from unrelated runtime logic.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, LLDB command/check support. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (19 markers), and debugger check lines. Active debugger surfaces: GDB (20 commands), LLDB (24 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 140 lines; directive summary includes 20 GDB, 24 LLDB, and 0 CDB commands. Relevant gates/exclusions: ignore-android, ignore-lldb, min-gdb-version:13.0, compile-flags:-g.
