# Research: sources/rust/tests/debuginfo/simd.rs

## Purpose
This file is a focused Rust compiler test fixture for debuginfo regression coverage for `simd`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Need a fix for LLDB first... | FIXME: LLVM generates invalid debug info for variables requiring | dynamic stack realignment, which is the case on s390x for vector | types with non-vector ABI..

## Important APIs/Data Structures
structs: `i8x16`, `i16x8`, `i32x4`, `i64x2`, `u8x16`, `u16x8`, `u32x4`, `u64x2`, `f32x4`, `f64x2`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`, `#![feature(repr_simd)]`, `#[repr(simd)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 12 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `ignore-lldb`, `ignore-s390x`, `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print vi8x16`, `gdb-check:$1 = simd::i8x16 ([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15])`, `gdb-command:print vi16x8`, `gdb-check:$2 = simd::i16x8 ([16, 17, 18, 19, 20, 21, 22, 23])`, plus 17 more directives.
Expected validation signals include 12 `gdb-command` entries; 10 `gdb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
