# Research: sources/rust/tests/debuginfo/static-method-on-struct-and-enum.rs

## Purpose
This file is a focused Rust compiler test fixture for debug information coverage for `static-method-on-struct-and-enum` type layout and value rendering. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: STRUCT | ENUM.

## Important APIs/Data Structures
structs: `Struct`; functions: `static_method`, `static_method`, `main`, `zzz`; enums: `Enum`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 16 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print arg1`, `gdb-check:$1 = 1`, `gdb-command:print arg2`, `gdb-check:$2 = 2`, `gdb-command:continue`, `gdb-command:print arg1`, plus 19 more directives.
Expected validation signals include 8 `gdb-command` entries; 5 `gdb-check` expectations; 8 `lldb-command` entries; 5 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
