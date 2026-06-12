# Research: sources/rust/tests/ui/structs/struct-size-with-drop-2895.rs

## Purpose

`sources/rust/tests/ui/structs/struct-size-with-drop-2895.rs` is a Rust UI-test source file for struct language behavior. It acts as a run-pass execution test, directives: run-pass, source note: ! Regression test for https://github.com/rust-lang/rust/issues/2895, key declarations include struct Cat, fn drop and keeps the compiler behavior around `struct-size-with-drop-2895.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Cat`, `Kitty`
- Fn declarations: `drop`, `main`
- Impl declarations: `Drop for Kitty`
- Imported or linked items: `use std::mem`
- Exercised APIs and mechanisms: runtime equality assertions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![allow(dead_code)]`
- Source-level dependencies: `use std::mem`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Layout-sensitive checks can regress on representation, padding, niche optimization, or target alignment assumptions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
