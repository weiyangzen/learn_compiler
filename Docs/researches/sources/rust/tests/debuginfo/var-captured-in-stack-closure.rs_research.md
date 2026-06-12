# Research: sources/rust/tests/debuginfo/var-captured-in-stack-closure.rs

## Purpose
This file is a focused Rust compiler test fixture for debuginfo regression coverage for `var-captured-in-stack-closure`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
structs: `Struct`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 36 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, LLDB, CDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print variable`, `gdb-check:$1 = 1`, `gdb-command:print constant`, `gdb-check:$2 = 2`, `gdb-command:print a_struct`, `gdb-check:$3 = var_captured_in_stack_closure::Struct {a: -3, b: 4.5, c: 5}`, plus 71 more directives.
Expected validation signals include 12 `gdb-command` entries; 10 `gdb-check` expectations; 12 `lldb-command` entries; 10 `lldb-check` expectations; 12 `cdb-command` entries; 22 `cdb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
