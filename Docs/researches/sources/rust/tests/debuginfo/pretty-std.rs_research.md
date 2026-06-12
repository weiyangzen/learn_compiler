# Research: sources/rust/tests/debuginfo/pretty-std.rs

## Purpose
This file is a focused Rust compiler test fixture for debugger pretty-printing coverage for `pretty-std` values. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: ignore-tidy-linelength | LLDB 1800+ tests were not tested in CI, broke, and now are disabled | NOTE: OSString is WTF-8 encoded which Windows debuggers don't understand. Verify the UTF-8 | portion displays correctly..

## Important APIs/Data Structures
functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 31 debugger commands and compare printed values or locations against annotations.

## Dependencies
imports `use std::collections::{LinkedList, VecDeque}`, `use std::ffi::OsString`; harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, LLDB, CDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; pretty-printer behavior may change independently of Rust semantics.

## Test/Build Signals
Harness directives/signals: `ignore-windows-gnu: #128981`, `ignore-android: FIXME(#10381)`, `compile-flags:-g`, `ignore-lldb`, `min-cdb-version: 10.0.18317.1001`, `ignore-backends: gcc`, `gdb-command: run`, `gdb-command: print slice`, `gdb-check:$1 = &[i32](size=4) = {0, 1, 2, 3}`, `gdb-command: print vec`, plus 94 more directives.
Expected validation signals include 11 `gdb-command` entries; 9 `gdb-check` expectations; 8 `lldb-command` entries; 7 `lldb-check` expectations; 12 `cdb-command` entries; 51 `cdb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`; `min-cdb-version: 10.0.18317.1001`.
