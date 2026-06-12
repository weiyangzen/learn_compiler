# Research: sources/rust/tests/debuginfo/numeric-types.rs

## Purpose
This Rust source is a debuginfo test focused on numeric primitive debugger rendering. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: The file mainly uses primitive/local values without declaring named composite types.
- Functions and entry points: `main`, `zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `nz_i8`, `nz_i16`, `nz_i32`, `nz_i64`, `nz_i128`, `nz_isize`, `nz_u8`, `nz_u16`, `nz_u32`, `nz_u64`, `nz_u128`, `nz_usize`
- Feature/representation attributes: No unstable feature or representation attribute is central in this file.

## Control Flow
Execution initializes deterministic locals, reaches a `zzz`/breakpoint marker, and then debugger commands evaluate variables or step through statements. The tiny program shape isolates debuginfo behavior from unrelated runtime logic.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, LLDB command/check support, CDB/Windows debugger command/check support, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: GDB (13 commands), LLDB (13 commands), CDB (37 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 288 lines; directive summary includes 13 GDB, 13 LLDB, and 37 CDB commands. Relevant gates/exclusions: compile-flags:-g, ignore-windows-gnu:#128981, only-64bit, min-cdb-version:10.0.26100.2161, ignore-backends:gcc.
