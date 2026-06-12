# Research: sources/rust/tests/debuginfo/unique-enum.rs

## Purpose
This file is a focused Rust compiler test fixture for debug information coverage for `unique-enum` type layout and value rendering. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: LLDB 1800+ tests were not tested in CI, broke, and now are disabled | The first element is to ensure proper alignment, irrespective of the machines word size. Since | the size of the discriminant value is machine dependent, this has be taken into account when | datatype layout should be predictable as in this case..

## Important APIs/Data Structures
enums: `ABC`, `Univariant`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 8 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; layout-sensitive or unsafe constructs make debugger rendering brittle.

## Test/Build Signals
Harness directives/signals: `ignore-lldb`, `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print *the_a`, `gdb-check:$1 = unique_enum::ABC::TheA{x: 0, y: 8970181431921507452}`, `gdb-command:print *the_b`, `gdb-check:$2 = unique_enum::ABC::TheB(0, 286331153, 286331153)`, `gdb-command:print *univariant`, plus 8 more directives.
Expected validation signals include 4 `gdb-command` entries; 3 `gdb-check` expectations; 4 `lldb-command` entries; 3 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
