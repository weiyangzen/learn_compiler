# Research: sources/rust/tests/debuginfo/tuple-in-struct.rs

## Purpose
This file is a focused Rust compiler test fixture for debug information coverage for `tuple-in-struct` type layout and value rendering. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Data-layout (padding signified by dots, one column = 2 bytes): | [a.bbc...ddddee..ffffg.hhi...].

## Important APIs/Data Structures
structs: `NoPadding1`, `NoPadding2`, `TupleInternalPadding`, `StructInternalPadding`, `BothInternallyPadded`, `SingleTuple`, `TuplePaddedAtEnd`, `StructPaddedAtEnd`, `BothPaddedAtEnd`, `MixedPadding`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 11 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print no_padding1`, `gdb-check:$1 = tuple_in_struct::NoPadding1 {x: (0, 1), y: 2, z: (3, 4, 5)}`, `gdb-command:print no_padding2`, `gdb-check:$2 = tuple_in_struct::NoPadding2 {x: (6, 7), y: ((8, 9), 10)}`, `gdb-command:print tuple_internal_padding`, `gdb-check:$3 = tuple_in_struct::TupleInternalPadding {x: (11, 12), y: (13, 14)}`, plus 14 more directives.
Expected validation signals include 11 `gdb-command` entries; 10 `gdb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
