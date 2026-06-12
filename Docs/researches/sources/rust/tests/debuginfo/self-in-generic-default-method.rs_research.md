# Research: sources/rust/tests/debuginfo/self-in-generic-default-method.rs

## Purpose
This file is a focused Rust compiler test fixture for source location, lexical scope, and variable visibility coverage for `self-in-generic-default-method`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: STACK BY REF | STACK BY VAL | OWNED BY REF | OWNED BY VAL.

## Important APIs/Data Structures
structs: `Struct`; traits: `Trait`; functions: `self_by_ref`, `self_by_val`, `self_owned`, `main`, `zzz`.
Key attributes include `#[derive(Copy, Clone)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 42 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print *self`, `gdb-check:$1 = self_in_generic_default_method::Struct {x: 987}`, `gdb-command:print arg1`, `gdb-check:$2 = -1`, `gdb-command:print arg2`, `gdb-check:$3 = 2`, plus 65 more directives.
Expected validation signals include 21 `gdb-command` entries; 15 `gdb-check` expectations; 21 `lldb-command` entries; 15 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
