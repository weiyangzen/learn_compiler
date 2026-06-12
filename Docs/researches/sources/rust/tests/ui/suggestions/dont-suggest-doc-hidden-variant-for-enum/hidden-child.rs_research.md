# Research: sources/rust/tests/ui/suggestions/dont-suggest-doc-hidden-variant-for-enum/hidden-child.rs

## Purpose

`sources/rust/tests/ui/suggestions/dont-suggest-doc-hidden-variant-for-enum/hidden-child.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: aux-build:hidden-child.rs, source note: Regression test for #153477. When a re-export is #[doc(hidden)], diagnostics should prefer, key declarations include fn main and keeps the compiler behavior around `hidden-child.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `main`
- Imported or linked items: `extern crate hidden_child`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `extern crate hidden_child`
- Compiletest auxiliary dependencies: `aux-build:hidden-child.rs`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: aux-build:hidden-child.rs
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `ERROR mismatched types`.
