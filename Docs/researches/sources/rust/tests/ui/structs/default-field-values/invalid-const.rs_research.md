# Research: sources/rust/tests/ui/structs/default-field-values/invalid-const.rs

## Purpose

`sources/rust/tests/ui/structs/default-field-values/invalid-const.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, key declarations include struct Bat, fn main and keeps the compiler behavior around `invalid-const.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Bat`, `Baz`
- Fn declarations: `main`
- Exercised APIs and mechanisms: panic path.
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Crate attributes: `#![feature(default_field_values, generic_const_exprs)]`, `#![allow(incomplete_features)]`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^ ERROR evaluation panicked: asdf`, and `^ ERROR attempt to compute '130_u8 + 130_u8', which would overflow`.
