# Research: sources/rust/tests/ui/structs/default-field-values/empty-struct.rs

## Purpose

`sources/rust/tests/ui/structs/default-field-values/empty-struct.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, source note: If an API wants users to always use `..` even if they specify all the fields, they should use a sentinel field. As of now, that field can't be made private so it is only constructable with this, key declarations include struct A, fn main and keeps the compiler behavior around `empty-struct.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `A`, `B`, `C`, `D`, `E`
- Fn declarations: `main`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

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
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `ERROR has no fields`.
