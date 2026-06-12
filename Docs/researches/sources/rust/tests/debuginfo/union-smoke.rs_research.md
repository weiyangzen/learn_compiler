# Research: sources/rust/tests/debuginfo/union-smoke.rs

## Purpose
This file is a focused Rust compiler test fixture for debug information coverage for `union-smoke` type layout and value rendering. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
unions: `U`; statics: `mut`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 6 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; layout-sensitive or unsafe constructs make debugger rendering brittle.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print u`, `gdb-check:$1 = union_smoke::U {a: (2, 2), b: 514}`, `gdb-command:print union_smoke::SU`, `gdb-check:$2 = union_smoke::U {a: (1, 1), b: 257}`, `lldb-command:run`, `lldb-command:v u`, plus 3 more directives.
Expected validation signals include 3 `gdb-command` entries; 2 `gdb-check` expectations; 3 `lldb-command` entries; 2 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
