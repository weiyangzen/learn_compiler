# Research: sources/rust/tests/debuginfo/limited-debuginfo.rs

## Purpose
This Rust source is a debuginfo test focused on limited debuginfo mode behavior. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `Struct`
- Functions and entry points: `main`, `zzz`, `some_function`, `some_other_function`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `some_variable`, `some_other_variable`
- Feature/representation attributes: No unstable feature or representation attribute is central in this file.

## Control Flow
Execution initializes deterministic locals, reaches a `zzz`/breakpoint marker, and then debugger commands evaluate variables or step through statements. The tiny program shape isolates debuginfo behavior from unrelated runtime logic.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-C debuginfo=1`, GDB command/check support, disabled Rust GDB pretty-printers to inspect raw compiler debuginfo, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: GDB (4 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 47 lines; directive summary includes 4 GDB, 0 LLDB, and 0 CDB commands. Relevant gates/exclusions: ignore-lldb, compile-flags:-C debuginfo=1, ignore-backends:gcc.
