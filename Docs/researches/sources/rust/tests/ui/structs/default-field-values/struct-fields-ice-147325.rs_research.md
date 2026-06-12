# Research: sources/rust/tests/ui/structs/default-field-values/struct-fields-ice-147325.rs

## Purpose

`sources/rust/tests/ui/structs/default-field-values/struct-fields-ice-147325.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, source note: ICE #147325: When the user mistakenly uses struct syntax to construct an enum, the field_idents and field_defaults functions will trigger an error, key declarations include struct Priv1, fn main and keeps the compiler behavior around `struct-fields-ice-147325.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Priv1`
- Fn declarations: `main`
- Imported or linked items: `mod m {`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Source-level dependencies: `mod m {`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `ERROR expected struct, variant or union type, found enum`, and `^ ERROR unit struct 'Priv1' is private`.
