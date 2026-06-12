# Research: sources/rust/tests/debuginfo/should-fail.rs

## Purpose
This file is a focused Rust compiler test fixture for debuginfo regression coverage for `should-fail`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: == Test [gdb|lldb]-[command|check] are parsed correctly ===.

## Important APIs/Data Structures
functions: `main`, `zzz`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 6 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB, CDB); source breakpoint comments such as `#break`.

## Risks
line tables, variable scopes, and optimizer decisions can make debugger expectations fragile.

## Test/Build Signals
Harness directives/signals: `should-fail`, `needs-run-enabled`, `compile-flags:-g`, `gdb-command: run`, `gdb-command: print x`, `gdb-check:$1 = 5`, `lldb-command:run`, `lldb-command:v x`, `lldb-check:[...] 5`, `cdb-command:g`, plus 2 more directives.
Expected validation signals include 2 `gdb-command` entries; 1 `gdb-check` expectations; 2 `lldb-command` entries; 1 `lldb-check` expectations; 2 `cdb-command` entries; 1 `cdb-check` expectations; `compile-flags:-g`.
