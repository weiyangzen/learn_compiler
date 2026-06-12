# Research: sources/rust/tests/ui/suggestions/dyn-incompatible-trait-should-use-self-2021-without-dyn.rs

## Purpose

`sources/rust/tests/ui/suggestions/dyn-incompatible-trait-should-use-self-2021-without-dyn.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: edition:2021, key declarations include trait A, fn f and keeps the compiler behavior around `dyn-incompatible-trait-should-use-self-2021-without-dyn.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Trait declarations: `A`, `B`, `C`
- Fn declarations: `f`, `main`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Crate attributes: `#![allow(bare_trait_objects)]`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: edition:2021
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^ ERROR expected a type, found a trait`, and `| ERROR expected a type, found a trait`.
