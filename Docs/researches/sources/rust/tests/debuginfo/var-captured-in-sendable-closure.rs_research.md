# Research: sources/rust/tests/debuginfo/var-captured-in-sendable-closure.rs

## Purpose
This file is a focused Rust compiler test fixture for debuginfo regression coverage for `var-captured-in-sendable-closure`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: The `self` argument of the following closure should be passed by value | to FnOnce::call_once(self, args), which gets codegened a bit differently | than the regular case. Let's make sure this is supported too..

## Important APIs/Data Structures
structs: `Struct`; functions: `main`, `do_something`, `zzz`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 11 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print constant`, `gdb-check:$1 = 1`, `gdb-command:print a_struct`, `gdb-check:$2 = var_captured_in_sendable_closure::Struct {a: -2, b: 3.5, c: 4}`, `gdb-command:print *owned`, `gdb-check:$3 = 5`, plus 11 more directives.
Expected validation signals include 7 `gdb-command` entries; 4 `gdb-check` expectations; 4 `lldb-command` entries; 3 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
