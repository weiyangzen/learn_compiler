# Research: sources/rust/tests/ui/suggestions/borrow-from-overloaded-deref-assign-issue-154826.rs

## Purpose

`sources/rust/tests/ui/suggestions/borrow-from-overloaded-deref-assign-issue-154826.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, source note: Regression test for #154826., key declarations include struct NonCopy, fn main and keeps the compiler behavior around `borrow-from-overloaded-deref-assign-issue-154826.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `NonCopy`
- Fn declarations: `main`
- Imported or linked items: `use std::rc::Rc`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `use std::rc::Rc`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^ ERROR cannot move out of an 'Rc'`, and `| HELP destructuring assignment cannot borrow from this expression; consider using a 'let' binding instead`.
