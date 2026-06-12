# Research: sources/rust/tests/debuginfo/zst-interferes-with-prologue.rs

## Purpose
This file is a focused Rust compiler test fixture for debuginfo regression coverage for `zst-interferes-with-prologue`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
structs: `Foo`; functions: `get_a`, `var_return`, `var_return_opt_unwrap`, `var_return_opt_match`, `var_return_opt_try`, `main`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint. Harness directives run 12 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB).

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `min-lldb-version: 310`, `compile-flags:-g`, `ignore-backends: gcc`, `gdb-command:break zst_interferes_with_prologue::Foo::var_return_opt_try`, `gdb-command:run`, `gdb-command:print self`, `gdb-command:next`, `gdb-command:print self`, `gdb-command:print $1 == $2`, `gdb-check:true`, plus 7 more directives.
Expected validation signals include 6 `gdb-command` entries; 1 `gdb-check` expectations; 6 `lldb-command` entries; 1 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
