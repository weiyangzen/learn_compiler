# Research: sources/rust/tests/debuginfo/reference-debuginfo.rs

## Purpose
This file is a focused Rust compiler test fixture for source location, lexical scope, and variable visibility coverage for `reference-debuginfo`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Copy of `borrowed-basic.rs` which enables the `ReferencePropagation` MIR pass. | That pass replaces debuginfo for `a => _x` where `_x = &b` to be `a => &b`, | and leaves codegen to create a ladder of allocations so as `*a == b`..

## Important APIs/Data Structures
functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`, `#![feature(f16)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 33 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g -Zmir-enable-passes=+ReferencePropagation,-ConstDebugInfo`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g -Zmir-enable-passes=+ReferencePropagation,-ConstDebugInfo`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print *bool_ref`, `gdb-check:$1 = true`, `gdb-command:print *int_ref`, `gdb-check:$2 = -1`, `gdb-command:print/d *char_ref`, `gdb-check:$3 = 97`, plus 57 more directives.
Expected validation signals include 17 `gdb-command` entries; 16 `gdb-check` expectations; 16 `lldb-command` entries; 15 `lldb-check` expectations; `compile-flags:-g -Zmir-enable-passes=+ReferencePropagation,-ConstDebugInfo`; `ignore-backends: gcc`.
