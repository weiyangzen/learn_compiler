# Research: sources/rust/tests/debuginfo/generic-method-on-generic-struct.rs

## Purpose
This Rust source is a debuginfo test focused on generic type/function monomorphization in debuginfo. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `Struct`
- Functions and entry points: `self_by_ref`, `self_by_val`, `self_owned`, `main`, `zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `stack`, `_`, `owned`
- Feature/representation attributes: No unstable feature or representation attribute is central in this file.

## Control Flow
Execution calls the target function or method with deterministic arguments, stops inside the callee or near the call site, and debugger commands inspect arguments, receiver values, frame names, and prologue/stepping locations.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, LLDB command/check support, disabled Rust GDB pretty-printers to inspect raw compiler debuginfo, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (3 markers), and debugger check lines. Active debugger surfaces: GDB (21 commands), LLDB (21 commands).

## Risks
The main risks are monomorphization and type identity drift. Changes to type uniquing, crate paths, symbol names, or generic metadata can make debugger output differ without changing runtime behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 139 lines; directive summary includes 21 GDB, 21 LLDB, and 0 CDB commands. Relevant gates/exclusions: compile-flags:-g, ignore-backends:gcc.
