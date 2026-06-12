# Research: sources/rust/tests/debuginfo/struct-in-struct.rs

## Purpose
This file is a focused Rust compiler test fixture for debug information coverage for `struct-in-struct` type layout and value rendering. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
structs: `Simple`, `InternalPadding`, `PaddingAtEnd`, `ThreeSimpleStructs`, `InternalPaddingParent`, `PaddingAtEndParent`, `Mixed`, `Bag`, `BagInBag`, `ThatsJustOverkill`, `Tree`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 13 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print three_simple_structs`, `gdb-check:$1 = struct_in_struct::ThreeSimpleStructs {x: struct_in_struct::Simple {x: 1}, y: struct_in_struct::Simple {x: 2}, z: struct_in_struct::Simple {x: 3}}`, `gdb-command:print internal_padding_parent`, `gdb-check:$2 = struct_in_struct::InternalPaddingParent {x: struct_in_struct::InternalPadding {x: 4, y: 5}, y: struct_in_struct::InternalPadding {x: 6, y: 7}, z: struct_in_struct::InternalPadding {x: 8, y: 9}}`, `gdb-command:print padding_at_end_parent`, `gdb-check:$3 = struct_in_struct::PaddingAtEndParent {x: struct_in_struct::PaddingAtEnd {x: 10, y: 11}, y: struct_in_struct::PaddingAtEnd {x: 12, y: 13}, z: struct_in_struct::PaddingAtEnd {x: 14, y: 15}}`, plus 17 more directives.
Expected validation signals include 4 `gdb-command` entries; 3 `gdb-check` expectations; 9 `lldb-command` entries; 8 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
