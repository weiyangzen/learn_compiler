# Research: sources/rust/tests/debuginfo/simple-lexical-scope.rs

## Purpose
This file is a focused Rust compiler test fixture for source location, lexical scope, and variable visibility coverage for `simple-lexical-scope`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
functions: `main`, `zzz`, `sentinel`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 30 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print x`, `gdb-check:$1 = false`, `gdb-command:continue`, `gdb-command:print x`, `gdb-check:$2 = false`, `gdb-command:continue`, plus 37 more directives.
Expected validation signals include 15 `gdb-command` entries; 7 `gdb-check` expectations; 15 `lldb-command` entries; 7 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
