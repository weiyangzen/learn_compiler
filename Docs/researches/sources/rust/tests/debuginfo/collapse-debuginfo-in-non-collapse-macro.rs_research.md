# Research: sources/rust/tests/debuginfo/collapse-debuginfo-in-non-collapse-macro.rs

## Purpose
This Rust source is a debuginfo test focused on collapsed macro debuginfo spans and stepping locations. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: The file mainly uses primitive/local values without declaring named composite types.
- Functions and entry points: `myprintln_impl`, `call1`, `call2`, `call3`, `main`
- Macros under test: `myprintln`, `proxy_println`, `remove_second_statement`, `add_second_statement`, `reorder_statements`
- Notable locals/constants: `rv`, `ret`
- Feature/representation attributes: `inline(never)`, `collapse_debuginfo(yes)`

## Control Flow
Execution starts in `main`, stops at the marked breakpoint, then debugger `next`/`frame` commands inspect how macro expansion sites are reported. The local macros expand calls and blocks whose line attribution is expected to collapse or remain expanded according to attributes and compile flags.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: GDB (30 commands).

## Risks
The main risk is span attribution drift: macro hygiene, expansion-site selection, or `collapse_debuginfo` flag/attribute precedence changes can shift line numbers while the Rust program still runs correctly. Debugger version differences can also alter frame formatting.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 124 lines; directive summary includes 30 GDB, 0 LLDB, and 0 CDB commands. Relevant gates/exclusions: ignore-lldb, compile-flags:-g, ignore-backends:gcc.
