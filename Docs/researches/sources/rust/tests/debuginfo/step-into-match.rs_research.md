# Research: sources/rust/tests/debuginfo/step-into-match.rs

## Purpose
This file is a focused Rust compiler test fixture for source location, lexical scope, and variable visibility coverage for `step-into-match`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: On Arm64 Windows, stepping at the end of a function on goes to the callsite, not the instruction | after it. | Enable line-based debugging and print lines after stepping..

## Important APIs/Data Structures
functions: `main`, `match_enum`, `match_int`, `match_tuple`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint. Harness directives run 113 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags: -g`.

## Integration Points
debugger test harness (GDB, CDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags: -g`, `ignore-android: FIXME(#10381)`, `ignore-aarch64-pc-windows-msvc: Stepping out of functions behaves differently.`, `ignore-backends: gcc`, `gdb-command: r`, `gdb-command: s`, `gdb-check:[...]match x {`, `gdb-command: s`, `gdb-check:[...]    Some(42) => 1,`, `gdb-command: s`, plus 215 more directives.
Expected validation signals include 49 `gdb-command` entries; 48 `gdb-check` expectations; 64 `cdb-command` entries; 60 `cdb-check` expectations; `compile-flags: -g`; `ignore-backends: gcc`.
