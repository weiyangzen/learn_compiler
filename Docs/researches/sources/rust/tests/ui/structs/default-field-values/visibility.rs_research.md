# Research: sources/rust/tests/ui/structs/default-field-values/visibility.rs

## Purpose

`sources/rust/tests/ui/structs/default-field-values/visibility.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, key declarations include struct Alpha, fn baz and keeps the compiler behavior around `visibility.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Alpha`, `S`
- Fn declarations: `baz`, `main`
- Imported or linked items: `mod bar {`, `use crate::foo::Alpha`
- Diagnostic anchors: 3 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Crate attributes: `#![feature(default_field_values)]`
- Source-level dependencies: `mod bar {`, `use crate::foo::Alpha`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `3` `//~` annotation(s), including `^ ERROR fields 'beta' and 'gamma' of struct 'Alpha' are private`, `ERROR fields 'beta' and 'gamma' of struct 'Alpha' are private`, and `ERROR field 'x' of struct 'S' is private`.
