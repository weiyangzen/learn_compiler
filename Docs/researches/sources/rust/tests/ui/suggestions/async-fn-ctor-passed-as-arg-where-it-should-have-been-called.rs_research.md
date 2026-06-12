# Research: sources/rust/tests/ui/suggestions/async-fn-ctor-passed-as-arg-where-it-should-have-been-called.rs

## Purpose

`sources/rust/tests/ui/suggestions/async-fn-ctor-passed-as-arg-where-it-should-have-been-called.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: edition:2018, run-rustfix, key declarations include fn foo and keeps the compiler behavior around `async-fn-ctor-passed-as-arg-where-it-should-have-been-called.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `foo`, `bar`, `main`
- Imported or linked items: `use std::future::Future`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Crate attributes: `#![allow(unused_variables)]`
- Source-level dependencies: `use std::future::Future`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: edition:2018, run-rustfix
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `ERROR E0277`.
