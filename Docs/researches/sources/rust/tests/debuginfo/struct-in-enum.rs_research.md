# Research: sources/rust/tests/debuginfo/struct-in-enum.rs

## Purpose
This file is a focused Rust compiler test fixture for debug information coverage for `struct-in-enum` type layout and value rendering. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: LLDB 1800+ tests were not tested in CI, broke, and now are disabled | The first element is to ensure proper alignment, irrespective of the machines word size. Since | the size of the discriminant value is machine dependent, this has be taken into account when | datatype layout should be predictable as in this case..

## Important APIs/Data Structures
structs: `Struct`; enums: `Regular`, `Univariant`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 9 debugger commands and compare printed values or locations against annotations.

## Dependencies
imports `use self::Regular::{Case1, Case2}`, `use self::Univariant::TheOnlyCase`; harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; layout-sensitive or unsafe constructs make debugger rendering brittle.

## Test/Build Signals
Harness directives/signals: `ignore-lldb`, `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:set print union on`, `gdb-command:run`, `gdb-command:print case1`, `gdb-check:$1 = struct_in_enum::Regular::Case1(0, struct_in_enum::Struct {x: 2088533116, y: 2088533116, z: 31868})`, `gdb-command:print case2`, `gdb-check:$2 = struct_in_enum::Regular::Case2(0, 1229782938247303441, 4369)`, plus 9 more directives.
Expected validation signals include 5 `gdb-command` entries; 3 `gdb-check` expectations; 4 `lldb-command` entries; 3 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
