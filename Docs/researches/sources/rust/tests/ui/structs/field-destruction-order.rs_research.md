# Research: sources/rust/tests/ui/structs/field-destruction-order.rs

## Purpose

`sources/rust/tests/ui/structs/field-destruction-order.rs` is a Rust UI-test source file for struct language behavior. It acts as a run-pass execution test, directives: run-pass, source note: In theory, it doesn't matter what order destructors are run in for rust because we have explicit ownership of values meaning that there's no need to, key declarations include static hit, struct A, fn drop and keeps the compiler behavior around `field-destruction-order.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `A`, `B`, `C`
- Static declarations: `hit`
- Fn declarations: `drop`, `main`
- Impl declarations: `Drop for A`, `Drop for B`
- Exercised APIs and mechanisms: runtime assertions, mutable static.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Crate attributes: `#![allow(dead_code)]`, `#![allow(non_upper_case_globals)]`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
