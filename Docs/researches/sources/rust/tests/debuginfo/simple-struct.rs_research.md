# Research: sources/rust/tests/debuginfo/simple-struct.rs

## Purpose
This file is a focused Rust compiler test fixture for debug information coverage for `simple-struct` type layout and value rendering. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
structs: `NoPadding16`, `NoPadding32`, `NoPadding64`, `NoPadding163264`, `InternalPadding`, `PaddingAtEnd`; statics: `mut`, `mut`, `mut`, `mut`, `mut`, `mut`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`, `#![allow(dead_code)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 27 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags: -g -Zmir-enable-passes=-CheckAlignment`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; layout-sensitive or unsafe constructs make debugger rendering brittle.

## Test/Build Signals
Harness directives/signals: `compile-flags: -g -Zmir-enable-passes=-CheckAlignment`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:print simple_struct::NO_PADDING_16`, `gdb-check:$1 = simple_struct::NoPadding16 {x: 1000, y: -1001}`, `gdb-command:print simple_struct::NO_PADDING_32`, `gdb-check:$2 = simple_struct::NoPadding32 {x: 1, y: 2, z: 3}`, `gdb-command:print simple_struct::NO_PADDING_64`, `gdb-check:$3 = simple_struct::NoPadding64 {x: 4, y: 5, z: 6}`, `gdb-command:print simple_struct::NO_PADDING_163264`, plus 44 more directives.
Expected validation signals include 20 `gdb-command` entries; 18 `gdb-check` expectations; 7 `lldb-command` entries; 6 `lldb-check` expectations; `compile-flags: -g -Zmir-enable-passes=-CheckAlignment`; `ignore-backends: gcc`.
