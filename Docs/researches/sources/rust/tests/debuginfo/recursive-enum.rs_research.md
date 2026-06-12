# Research: sources/rust/tests/debuginfo/recursive-enum.rs

## Purpose
This file is a focused Rust compiler test fixture for debug information coverage for `recursive-enum` type layout and value rendering. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Test whether compiling a recursive enum definition crashes debug info generation. The test case | is taken from issue #11083 and #135093. | EXPANDING RECURSIVE.

## Important APIs/Data Structures
structs: `Window`, `WindowCallbacks`, `Indirect`; enums: `ExpandingRecursive`; functions: `main`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint. Harness directives run 1 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB).

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `ignore-lldb`, `compile-flags:-g`, `disable-gdb-pretty-printers`, `gdb-command:run`.
Expected validation signals include 1 `gdb-command` entries; `compile-flags:-g`.
