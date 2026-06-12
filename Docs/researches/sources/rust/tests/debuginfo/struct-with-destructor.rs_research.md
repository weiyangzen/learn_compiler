# Research: sources/rust/tests/debuginfo/struct-with-destructor.rs

## Purpose
This file is a focused Rust compiler test fixture for debug information coverage for `struct-with-destructor` type layout and value rendering. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: The compiler adds a 'destructed' boolean field to structs implementing Drop. This field is used | at runtime to prevent drop() to be executed more than once. | This field must be incorporated by the debug info generation. Otherwise the debugger assumes a | wrong size/layout for the struct..

## Important APIs/Data Structures
structs: `NoDestructor`, `WithDestructor`, `NoDestructorGuarded`, `WithDestructorGuarded`, `NestedInner`, `NestedOuter`; functions: `drop`, `drop`, `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 10 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print simple`, `gdb-check:$1 = struct_with_destructor::WithDestructor {x: 10, y: 20}`, `gdb-command:print noDestructor`, `gdb-check:$2 = struct_with_destructor::NoDestructorGuarded {a: struct_with_destructor::NoDestructor {x: 10, y: 20}, guard: -1}`, `gdb-command:print withDestructor`, `gdb-check:$3 = struct_with_destructor::WithDestructorGuarded {a: struct_with_destructor::WithDestructor {x: 10, y: 20}, guard: -1}`, plus 11 more directives.
Expected validation signals include 5 `gdb-command` entries; 4 `gdb-check` expectations; 5 `lldb-command` entries; 4 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
