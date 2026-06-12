# Research: sources/rust/tests/debuginfo/vec-slices.rs

## Purpose
This file is a focused Rust compiler test fixture for debugger visibility for standard-library/runtime values in `vec-slices`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: ^ test temporarily disabled as it fails under gdb 15.

## Important APIs/Data Structures
structs: `AStruct`; statics: `VECT_SLICE`, `mut`; functions: `main`, `zzz`.
Key attributes include `#![allow(dead_code, unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 25 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; layout-sensitive or unsafe constructs make debugger rendering brittle.

## Test/Build Signals
Harness directives/signals: `ignore-gdb-version: 15.0 - 99.0`, `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print empty.length`, `gdb-check:$1 = 0`, `gdb-command:print singleton.length`, `gdb-check:$2 = 1`, `gdb-command:print *(singleton.data_ptr as *const [i64; 1])`, plus 42 more directives.
Expected validation signals include 18 `gdb-command` entries; 17 `gdb-check` expectations; 7 `lldb-command` entries; 6 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
