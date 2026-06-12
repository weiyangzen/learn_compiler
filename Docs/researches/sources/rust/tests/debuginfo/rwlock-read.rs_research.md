# Research: sources/rust/tests/debuginfo/rwlock-read.rs

## Purpose
This file is a focused Rust compiler test fixture for debugger visibility for standard-library/runtime values in `rwlock-read`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Testing the display of RwLock and RwLockReadGuard in cdb. | cdb-only.

## Important APIs/Data Structures
functions: `main`, `zzz`.
Key attributes include `#[allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 3 debugger commands and compare printed values or locations against annotations.

## Dependencies
imports `use std::sync::RwLock`; harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (CDB); source breakpoint comments such as `#break`.

## Risks
runtime scheduling or synchronization state can affect observations.

## Test/Build Signals
Harness directives/signals: `min-cdb-version: 10.0.18317.1001`, `compile-flags:-g`, `cdb-command:g`, `cdb-command:dx l`, `cdb-check:l                [Type: std::sync::poison::rwlock::RwLock<i32>]`, `cdb-check:    [...] poison           [Type: std::sync::poison::Flag]`, `cdb-check:    [...] data             : 0 [Type: core::cell::UnsafeCell<i32>]`, `cdb-command:dx r`, `cdb-check:r                [Type: std::sync::poison::rwlock::RwLockReadGuard<i32>]`, `cdb-check:    [...] data             : NonNull([...]: 0) [Type: core::ptr::non_null::NonNull<i32>]`, plus 1 more directives.
Expected validation signals include 3 `cdb-command` entries; 6 `cdb-check` expectations; `compile-flags:-g`; `min-cdb-version: 10.0.18317.1001`.
