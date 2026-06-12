# Research: sources/rust/tests/debuginfo/cross-crate-spans.rs

## Purpose
This Rust source is a debuginfo test focused on cross-crate debuginfo, spans, and type uniquing. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: The file mainly uses primitive/local values without declaring named composite types.
- Functions and entry points: `main`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `_`
- Feature/representation attributes: No unstable feature or representation attribute is central in this file.

## Control Flow
Execution initializes deterministic locals, reaches a `zzz`/breakpoint marker, and then debugger commands evaluate variables or step through statements. The tiny program shape isolates debuginfo behavior from unrelated runtime logic.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, LLDB command/check support, disabled Rust GDB pretty-printers to inspect raw compiler debuginfo, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (0 markers), and debugger check lines. Active debugger surfaces: GDB (10 commands), LLDB (10 commands).

## Risks
The main risks are monomorphization and type identity drift. Changes to type uniquing, crate paths, symbol names, or generic metadata can make debugger output differ without changing runtime behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 62 lines; directive summary includes 10 GDB, 10 LLDB, and 0 CDB commands. Relevant gates/exclusions: compile-flags:-g, ignore-backends:gcc.
