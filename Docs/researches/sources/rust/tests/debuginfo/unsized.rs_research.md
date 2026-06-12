# Research: sources/rust/tests/debuginfo/unsized.rs

## Purpose
This file is a focused Rust compiler test fixture for debuginfo regression coverage for `unsized`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: ^ https://sourceware.org/bugzilla/show_bug.cgi?id=30330 | We expect `a`, `b`, and `c` to all be fat pointers. | `a` and `b` should be slice-like and thus have a `data_ptr` and `length` field. | `c` should be trait-object-like and thus have a `pointer` and `vtable` field..

## Important APIs/Data Structures
structs: `Foo`; functions: `main`, `zzz`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 10 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, CDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-gdb-version: 13.1 - 99.0`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print a`, `gdb-check:$1 = &unsized::Foo<[u8]> {data_ptr: [...], length: 4}`, `gdb-command:print b`, `gdb-check:$2 = &unsized::Foo<unsized::Foo<[u8]>> {data_ptr: [...], length: 4}`, `gdb-command:print c`, plus 20 more directives.
Expected validation signals include 5 `gdb-command` entries; 4 `gdb-check` expectations; 5 `cdb-command` entries; 12 `cdb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
