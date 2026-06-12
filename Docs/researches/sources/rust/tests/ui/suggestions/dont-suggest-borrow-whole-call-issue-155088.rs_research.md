# Research: sources/rust/tests/ui/suggestions/dont-suggest-borrow-whole-call-issue-155088.rs

## Purpose

`sources/rust/tests/ui/suggestions/dont-suggest-borrow-whole-call-issue-155088.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, key declarations include fn foo and keeps the compiler behavior around `dont-suggest-borrow-whole-call-issue-155088.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `foo`, `main`
- Imported or linked items: `use std::borrow::Borrow`
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- Source-level dependencies: `use std::borrow::Borrow`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `^ ERROR the trait bound '&String: Borrow<str>' is not satisfied`.
