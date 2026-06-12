# Research: sources/rust/tests/debuginfo/vec.rs

## Purpose
This file is a focused Rust compiler test fixture for debugger visibility for standard-library/runtime values in `vec`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
statics: `mut`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 5 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; layout-sensitive or unsafe constructs make debugger rendering brittle.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print a`, `gdb-check:$1 = [1, 2, 3]`, `gdb-command:print vec::VECT`, `gdb-check:$2 = [4, 5, 6]`, `lldb-command:run`, `lldb-command:v a`, plus 1 more directives.
Expected validation signals include 3 `gdb-command` entries; 2 `gdb-check` expectations; 2 `lldb-command` entries; 1 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
