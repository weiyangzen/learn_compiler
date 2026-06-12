# Research: sources/rust/tests/debuginfo/pretty-slices.rs

## Purpose
This file is a focused Rust compiler test fixture for debugger pretty-printing coverage for `pretty-slices` values. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
functions: `b`, `main`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint. Harness directives run 10 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; pretty-printer behavior may change independently of Rust semantics.

## Test/Build Signals
Harness directives/signals: `ignore-android: FIXME(#10381)`, `ignore-windows-gnu: #128981`, `compile-flags:-g`, `ignore-backends: gcc`, `gdb-command: run`, `gdb-command: print slice`, `gdb-check: $1 = &[i32](size=3) = {0, 1, 2}`, `gdb-command: print mut_slice`, `gdb-check: $2 = &mut [i32](size=4) = {2, 3, 5, 7}`, `gdb-command: print str_slice`, plus 12 more directives.
Expected validation signals include 5 `gdb-command` entries; 4 `gdb-check` expectations; 5 `lldb-command` entries; 4 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
