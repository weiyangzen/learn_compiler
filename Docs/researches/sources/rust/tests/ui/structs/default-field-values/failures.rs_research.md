# Research: sources/rust/tests/ui/structs/default-field-values/failures.rs

## Purpose

`sources/rust/tests/ui/structs/default-field-values/failures.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, directives: dont-require-annotations: HELP, key declarations include const S, struct S, enum E, trait T, fn foo and keeps the compiler behavior around `failures.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `S`, `Foo`, `Bar`, `Qux`, `Rak`
- Enum declarations: `E`
- Union declarations: `U`
- Trait declarations: `T`
- Const declarations: `S`, `K`, `fn`
- Fn declarations: `foo`, `main`
- Impl declarations: `Qux<C>`, `T for Qux<C>`
- Diagnostic anchors: 8 embedded expectation marker(s) document compile-time failures or suggestions.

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

- Compiletest directives: dont-require-annotations: HELP
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `8` `//~` annotation(s), including `ERROR the trait bound 'S: Default' is not satisfied`, `ERROR default fields are not supported in tuple structs`, `ERROR the '#[default]' attribute may only be used on unit enum variants`, and `ERROR unions cannot have default field values`.
