# Research: sources/rust/tests/ui/structs/default-field-values-non_exhaustive.rs

## Purpose

`sources/rust/tests/ui/structs/default-field-values-non_exhaustive.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, key declarations include struct Foo, enum Bar, fn main and keeps the compiler behavior around `default-field-values-non_exhaustive.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Foo`
- Enum declarations: `Bar`
- Fn declarations: `main`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Crate attributes: `#![feature(default_field_values)]`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `ERROR '#[non_exhaustive]' can't be used to annotate items with default field values`, and `ERROR default variant must be exhaustive`.
