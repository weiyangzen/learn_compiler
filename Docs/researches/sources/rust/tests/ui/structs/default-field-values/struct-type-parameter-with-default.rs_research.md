# Research: sources/rust/tests/ui/structs/default-field-values/struct-type-parameter-with-default.rs

## Purpose

`sources/rust/tests/ui/structs/default-field-values/struct-type-parameter-with-default.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, source note: Test for #147748, providing additional clarification that default field values aren't compatible with type parameters unless going through the type parameter., key declarations include struct Foo, fn main and keeps the compiler behavior around `struct-type-parameter-with-default.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Foo`
- Fn declarations: `main`
- Diagnostic anchors: 4 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![feature(default_field_values)]`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `4` `//~` annotation(s), including `NOTE: expected this type parameter`, `^ ERROR: mismatched types`, `| NOTE: expected type parameter`, and `| NOTE: the type of default fields referencing type parameters can't be assumed inside the struct defining them`.
