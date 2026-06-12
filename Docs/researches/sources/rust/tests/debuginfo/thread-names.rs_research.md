# Research: sources/rust/tests/debuginfo/thread-names.rs

## Purpose
This file is a focused Rust compiler test fixture for debugger visibility for standard-library/runtime values in `thread-names`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: We can't set the main thread name on Linux because it renames the process (#97191).

## Important APIs/Data Structures
functions: `main`, `zzz`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 7 debugger commands and compare printed values or locations against annotations.

## Dependencies
imports `use std::thread`; harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, LLDB, CDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; runtime scheduling or synchronization state can affect observations.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `revisions: macos win`, `[macos] only-macos`, `[win] only-windows`, `ignore-sgx`, `ignore-windows-gnu: gdb on windows-gnu does not print thread names`, `gdb-command:run`, `gdb-command:info threads`, `gdb-check:  1    Thread [...] [...] "main" [...]`, `gdb-check:* 2    Thread [...] [...] "my new thread" [...]`, plus 9 more directives.
Expected validation signals include 2 `gdb-command` entries; 2 `gdb-check` expectations; 3 `lldb-command` entries; 2 `lldb-check` expectations; 2 `cdb-command` entries; 2 `cdb-check` expectations; `compile-flags:-g`; `revisions: macos win`.
