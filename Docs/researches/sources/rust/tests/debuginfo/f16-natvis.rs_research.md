# Research: sources/rust/tests/debuginfo/f16-natvis.rs

## Purpose
This Rust source is a debuginfo test focused on half-precision float debuginfo and NatVis integration. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: The file mainly uses primitive/local values without declaring named composite types.
- Functions and entry points: `main`, `_zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `v0_0`, `neg_0_0`, `v1_0`, `v1_5`, `v72_3`, `neg_0_126`, `v0_00003`, `neg_0_00004`, `max`, `min`, `inf`, `neg_inf`
- Feature/representation attributes: `f16`

## Control Flow
Execution initializes deterministic locals, reaches a `zzz`/breakpoint marker, and then debugger commands evaluate variables or step through statements. The tiny program shape isolates debuginfo behavior from unrelated runtime logic.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, CDB/Windows debugger command/check support. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: CDB (15 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 59 lines; directive summary includes 0 GDB, 0 LLDB, and 15 CDB commands. Relevant gates/exclusions: compile-flags:-g, only-msvc.
