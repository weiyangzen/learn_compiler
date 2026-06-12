# Research: sources/rust/tests/ui/suggestions/dont-wrap-ambiguous-receivers.rs

## Purpose

`sources/rust/tests/ui/suggestions/dont-wrap-ambiguous-receivers.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: edition:2015, key declarations include struct Chaenomeles, trait Apple, fn pick and keeps the compiler behavior around `dont-wrap-ambiguous-receivers.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Chaenomeles`
- Trait declarations: `Apple`, `Peach`
- Fn declarations: `pick`, `main`
- Impl declarations: `Apple for Chaenomeles`, `Peach for Box<Mango>`, `Peach for Chaenomeles`
- Imported or linked items: `mod banana {`
- Diagnostic anchors: 3 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `mod banana {`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: edition:2015
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `3` `//~` annotation(s), including `^ HELP the following traits which provide 'pick' are implemented but not in scope`, `^ ERROR no method named`, and `| HELP items from traits can only be used if the trait is in scope`.
