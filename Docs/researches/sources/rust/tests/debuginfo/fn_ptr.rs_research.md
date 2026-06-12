# Research: sources/rust/tests/debuginfo/fn_ptr.rs

## Purpose
This Rust source is a debuginfo test focused on function pointer debug representation. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `MyStruct`, `NonRecStruct`, `BasicFnPtr`, `MyFnPtr`, `NonRecFnPtr`
- Functions and entry points: `main`, `_zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `basic`, `paramless`, `my_struct`, `non_rec_struct`
- Feature/representation attributes: `inline(never)`

## Control Flow
Execution initializes deterministic locals, reaches a `zzz`/breakpoint marker, and then debugger commands evaluate variables or step through statements. The tiny program shape isolates debuginfo behavior from unrelated runtime logic.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, CDB/Windows debugger command/check support. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: CDB (5 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 52 lines; directive summary includes 0 GDB, 0 LLDB, and 5 CDB commands. Relevant gates/exclusions: only-cdb, compile-flags:-g.
