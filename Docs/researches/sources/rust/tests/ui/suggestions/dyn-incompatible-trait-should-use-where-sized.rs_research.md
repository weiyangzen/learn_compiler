# Research: sources/rust/tests/ui/suggestions/dyn-incompatible-trait-should-use-where-sized.rs

## Purpose

`sources/rust/tests/ui/suggestions/dyn-incompatible-trait-should-use-where-sized.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: run-rustfix, key declarations include trait Trait, fn foo and keeps the compiler behavior around `dyn-incompatible-trait-should-use-where-sized.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Trait declarations: `Trait`, `Other`
- Fn declarations: `foo`, `bar`, `main`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Crate attributes: `#![allow(unused_variables, dead_code)]`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: run-rustfix
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `ERROR invalid 'self' parameter type`, and `ERROR the trait 'Trait' is not dyn compatible`.
