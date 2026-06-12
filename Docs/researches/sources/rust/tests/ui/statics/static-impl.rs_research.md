# Research: sources/rust/tests/ui/statics/static-impl.rs

## Purpose

`sources/rust/tests/ui/statics/static-impl.rs` is a Rust UI-test source file for static item semantics. It acts as a run-pass execution test, directives: run-pass, key declarations include trait plus, fn plus and keeps the compiler behavior around `static-impl.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Trait declarations: `plus`, `uint_utils`, `vec_utils`
- Fn declarations: `plus`, `str`, `multi`, `length_`, `iter_`, `map_`, `main`
- Impl declarations: `plus for usize`, `plus for String`, `uint_utils for usize`, `vec_utils<T> for Vec<T>`
- Imported or linked items: `mod a {`, `use crate::plus`, `mod b {`
- Exercised APIs and mechanisms: runtime equality assertions.
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![allow(non_camel_case_types)]`
- Source-level dependencies: `mod a {`, `use crate::plus`, `mod b {`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `WARN method 'iter_' is never used`.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
