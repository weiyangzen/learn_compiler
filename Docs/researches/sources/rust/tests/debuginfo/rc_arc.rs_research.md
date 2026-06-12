# Research: sources/rust/tests/debuginfo/rc_arc.rs

## Purpose
This file is a focused Rust compiler test fixture for debugger visibility for standard-library/runtime values in `rc_arc`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
functions: `main`, `inc_ref_count`, `zzz`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 19 debugger commands and compare printed values or locations against annotations.

## Dependencies
imports `use std::fmt::Debug`, `use std::rc::Rc`, `use std::sync::Arc`; harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, LLDB, CDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; runtime scheduling or synchronization state can affect observations.

## Test/Build Signals
Harness directives/signals: `ignore-windows-gnu: #128981`, `compile-flags:-g`, `min-cdb-version: 10.0.18317.1001`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print rc`, `gdb-check:[...]$1 = Rc(strong=11, weak=1) = {value = 111, strong = 11, weak = 1}`, `gdb-command:print arc`, `gdb-check:[...]$2 = Arc(strong=21, weak=1) = {value = 222, strong = 21, weak = 1}`, `lldb-command:run`, plus 69 more directives.
Expected validation signals include 3 `gdb-command` entries; 2 `gdb-check` expectations; 3 `lldb-command` entries; 2 `lldb-check` expectations; 13 `cdb-command` entries; 52 `cdb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`; `min-cdb-version: 10.0.18317.1001`.
