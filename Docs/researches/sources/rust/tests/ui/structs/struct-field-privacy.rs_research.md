# Research: sources/rust/tests/ui/structs/struct-field-privacy.rs

## Purpose

`sources/rust/tests/ui/structs/struct-field-privacy.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, directives: aux-build:struct_field_privacy.rs, key declarations include struct A, fn test and keeps the compiler behavior around `struct-field-privacy.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `A`, `B`, `Z`
- Fn declarations: `test`, `main`
- Imported or linked items: `extern crate struct_field_privacy as xc`, `mod inner {`
- Diagnostic anchors: 5 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Source-level dependencies: `extern crate struct_field_privacy as xc`, `mod inner {`
- Compiletest auxiliary dependencies: `aux-build:struct_field_privacy.rs`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.

## Test and Build Signals

- Compiletest directives: aux-build:struct_field_privacy.rs
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `5` `//~` annotation(s), including `ERROR: field 'a' of struct 'inner::A' is private`, `ERROR: field 'b' of struct 'inner::B' is private`, `ERROR: field 'a' of struct 'xc::A' is private`, and `ERROR: field 'b' of struct 'xc::B' is private`.
