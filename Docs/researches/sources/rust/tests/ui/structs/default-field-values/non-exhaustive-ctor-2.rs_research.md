# Research: sources/rust/tests/ui/structs/default-field-values/non-exhaustive-ctor-2.rs

## Purpose

`sources/rust/tests/ui/structs/default-field-values/non-exhaustive-ctor-2.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, directives: aux-build:struct_field_default.rs, key declarations include struct S, fn main and keeps the compiler behavior around `non-exhaustive-ctor-2.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `S`, `Priv1`, `Priv2`
- Fn declarations: `main`
- Imported or linked items: `extern crate struct_field_default as xc`, `use m::S`, `mod m {`
- Diagnostic anchors: 5 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Crate attributes: `#![feature(default_field_values)]`
- Source-level dependencies: `extern crate struct_field_default as xc`, `use m::S`, `mod m {`
- Compiletest auxiliary dependencies: `aux-build:struct_field_default.rs`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.

## Test and Build Signals

- Compiletest directives: aux-build:struct_field_default.rs
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `5` `//~` annotation(s), including `^ ERROR missing field 'field2'`, `| ERROR struct 'Priv1' is private`, `^ ERROR struct 'Priv1' is private`, and `| ERROR unit struct 'Priv2' is private`.
