# Research: sources/rust/tests/ui/suggestions/dont-suggest-foreign-doc-hidden.rs

## Purpose

`sources/rust/tests/ui/suggestions/dont-suggest-foreign-doc-hidden.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: edition:2015, aux-build:hidden-struct.rs, key declarations include struct Foo, fn test and keeps the compiler behavior around `dont-suggest-foreign-doc-hidden.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Foo`
- Fn declarations: `test`, `test2`, `test3`, `test4`, `test5`, `test6`, `main`
- Imported or linked items: `extern crate hidden_struct`, `mod local {`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Source-level dependencies: `extern crate hidden_struct`, `mod local {`
- Compiletest auxiliary dependencies: `aux-build:hidden-struct.rs`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: edition:2015, aux-build:hidden-struct.rs
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^ ERROR [E0425]`, and `^ ERROR [E0277]`.
