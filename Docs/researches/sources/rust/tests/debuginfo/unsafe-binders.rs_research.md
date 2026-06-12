# Research: sources/rust/tests/debuginfo/unsafe-binders.rs

## Purpose
This file is a focused Rust compiler test fixture for debuginfo regression coverage for `unsafe-binders`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Tests that debuginfo is correctly generated for `unsafe<'a> T` binder types..

## Important APIs/Data Structures
structs: `Wrapper`, `Binder`; functions: `main`, `gugugaga`.
Key attributes include `#![feature(unsafe_binders)]`, `#[expect(incomplete_features)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint. Harness directives run 10 debugger commands and compare printed values or locations against annotations.

## Dependencies
imports `use std::unsafe_binder::{unwrap_binder, wrap_binder}`; harness flags `compile-flags: -g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; layout-sensitive or unsafe constructs make debugger rendering brittle.

## Test/Build Signals
Harness directives/signals: `compile-flags: -g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:whatis binder_i32`, `gdb-check:type = unsafe &i32`, `gdb-command:print unwrapped_i32`, `gdb-check:$1 = 67`, `gdb-command:whatis no_lifetime`, `gdb-check:type = unsafe i32`, plus 12 more directives.
Expected validation signals include 10 `gdb-command` entries; 9 `gdb-check` expectations; `compile-flags: -g`; `ignore-backends: gcc`.
