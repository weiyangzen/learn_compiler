# Research: sources/rust/tests/debuginfo/msvc-pretty-enums.rs

## Purpose
This Rust source is a debuginfo test focused on enum layout, discriminants, and pretty-printing. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `CStyleEnum`, `NicheLayoutEnum`, `Empty`, `NicheLayoutWithFields1`, `NicheLayoutWithFields2`, `NicheLayoutWithFields3`, `Wrapping128`, `Wrapping128Niche`, `DirectTag128`, `ArbitraryDiscr`, `CStyleU128`, `CStyleI128`
- Functions and entry points: `main`, `zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `a`, `b`, `c`, `d`, `e`, `f`, `g`, `h`, `i`, `j`, `k`, `l`
- Feature/representation attributes: `pattern_types`, `pattern_type_macro`, `repr(transparent)`, `repr(i128)`, `repr(u32)`, `repr(u128)`

## Control Flow
Execution initializes deterministic locals, reaches a `zzz`/breakpoint marker, and then debugger commands evaluate variables or step through statements. The tiny program shape isolates debuginfo behavior from unrelated runtime logic.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, LLDB command/check support, CDB/Windows debugger command/check support. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: LLDB (23 commands), CDB (42 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 372 lines; directive summary includes 0 GDB, 23 LLDB, and 42 CDB commands. Relevant gates/exclusions: only-msvc, ignore-lldb, ignore-gdb, compile-flags:-g.
