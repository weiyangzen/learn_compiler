# Research: sources/rust/tests/ui/stats/input-stats.rs

## Purpose

`sources/rust/tests/ui/stats/input-stats.rs` is a Rust UI-test source file for compiler statistics reporting. It acts as a check-pass compilation test, directives: edition:2015, check-pass, compile-flags: -Zinput-stats, only-64bit, needs-asm-support, ... (2 more), source note: layout randomization affects the hir stat output Filter out the percentages because a change to a single count can affect, key declarations include enum E, trait Go, fn go and keeps the compiler behavior around `input-stats.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Enum declarations: `E`
- Trait declarations: `Go`
- Type declarations: `G`
- Fn declarations: `go`, `f2`, `main`
- Impl declarations: `Go for E<'a, T>`
- Imported or linked items: `use std::arch::asm`, `use std::fmt::Debug`, `use std::ffi::c_void`

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Crate attributes: `#![allow(dead_code)]`
- Source-level dependencies: `use std::arch::asm`, `use std::fmt::Debug`, `use std::ffi::c_void`

## Integration Points

- Located under `tests/ui/stats`, so it is consumed by rustc compiletest as part of the UI suite for compiler statistics reporting.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.

## Test and Build Signals

- Compiletest directives: edition:2015, check-pass, compile-flags: -Zinput-stats, only-64bit, needs-asm-support, needs-deterministic-layouts, normalize-stderr: "\([0-9 ][0-9]\.[0-9]%\)" -> "(NN.N%)"
- Expected mode: check-pass compilation test.
- Custom compile flags are part of the test surface and should be preserved when moving or minimizing the file.
