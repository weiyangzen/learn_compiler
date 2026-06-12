# Research: sources/rust/tests/ui/structs/rec-align-u32.rs

## Purpose

`sources/rust/tests/ui/structs/rec-align-u32.rs` is a Rust UI-test source file for struct language behavior. It acts as a run-pass execution test, directives: run-pass, source note: Issue #2303, key declarations include struct Inner, fn align and keeps the compiler behavior around `rec-align-u32.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Inner`, `Outer`
- Fn declarations: `align`, `size`, `main`
- Imported or linked items: `use std::mem`, `mod m {`
- Exercised APIs and mechanisms: runtime equality assertions, stdout output, formatting macro.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Crate attributes: `#![allow(dead_code)]`, `#![allow(unused_unsafe)]`, `#![feature(rustc_attrs)]`
- Source-level dependencies: `use std::mem`, `mod m {`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.
- Layout-sensitive checks can regress on representation, padding, niche optimization, or target alignment assumptions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
