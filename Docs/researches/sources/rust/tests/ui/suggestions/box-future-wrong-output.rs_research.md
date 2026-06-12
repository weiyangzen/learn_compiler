# Research: sources/rust/tests/ui/suggestions/box-future-wrong-output.rs

## Purpose

`sources/rust/tests/ui/suggestions/box-future-wrong-output.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: edition:2018, source note: Issue #72117, key declarations include trait FutureExt, fn boxed and keeps the compiler behavior around `box-future-wrong-output.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Trait declarations: `FutureExt`
- Type declarations: `BoxFuture`
- Fn declarations: `boxed`, `main`
- Impl declarations: `FutureExt for T where T: Future`
- Imported or linked items: `use core::future::Future`, `use core::pin::Pin`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `use core::future::Future`, `use core::pin::Pin`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: edition:2018
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR: mismatched types`.
