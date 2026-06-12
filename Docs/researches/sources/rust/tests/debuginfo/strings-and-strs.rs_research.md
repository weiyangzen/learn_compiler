# Research: sources/rust/tests/debuginfo/strings-and-strs.rs

## Purpose
This file is a focused Rust compiler test fixture for debugger visibility for standard-library/runtime values in `strings-and-strs`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: LLDB 1800+ tests were not tested in CI, broke, and now are disabled.

## Important APIs/Data Structures
structs: `Foo`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 12 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; runtime scheduling or synchronization state can affect observations.

## Test/Build Signals
Harness directives/signals: `min-gdb-version: 14.0`, `ignore-lldb`, `compile-flags:-g`, `disable-gdb-pretty-printers`, `gdb-command:run`, `gdb-command:print plain_string`, `gdb-check:$1 = alloc::string::String {vec: alloc::vec::Vec<u8, alloc::alloc::Global> {buf: alloc::raw_vec::RawVec<u8, alloc::alloc::Global> {inner: alloc::raw_vec::RawVecInner<alloc::alloc::Global> {ptr: core::ptr::unique::Unique<u8> {pointer: core::ptr::non_null::NonNull<u8> {pointer: 0x[...]}, _marker: core::marker::PhantomData<u8>}, cap: core::num::niche_types::UsizeNoHighBit (5), alloc: alloc::alloc::Global}, _marker: core::marker::PhantomData<u8>}, len: 5}}`, `gdb-command:print plain_str`, `gdb-check:$2 = "Hello"`, `gdb-command:print str_in_struct`, plus 16 more directives.
Expected validation signals include 6 `gdb-command` entries; 5 `gdb-check` expectations; 6 `lldb-command` entries; 5 `lldb-check` expectations; `compile-flags:-g`.
