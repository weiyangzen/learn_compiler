# Research: sources/rust/tests/debuginfo/shadowed-argument.rs

## Purpose
This file is a focused Rust compiler test fixture for source location, lexical scope, and variable visibility coverage for `shadowed-argument`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
functions: `a_function`, `main`, `zzz`, `sentinel`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 20 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print x`, `gdb-check:$1 = false`, `gdb-command:print y`, `gdb-check:$2 = true`, `gdb-command:continue`, `gdb-command:print x`, plus 25 more directives.
Expected validation signals include 10 `gdb-command` entries; 6 `gdb-check` expectations; 10 `lldb-command` entries; 6 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
