# Research: sources/rust/tests/ui/suggestions/core-std-import-order-issue-83564.rs

## Purpose

`sources/rust/tests/ui/suggestions/core-std-import-order-issue-83564.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: edition:2018, run-rustfix, revisions: no_std std, [no_std]compile-flags: -C panic=abort, source note: This is a regression test for #83564. For some reason, Rust 2018 or higher is required to reproduce the bug., key declarations include fn main and keeps the compiler behavior around `core-std-import-order-issue-83564.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `main`, `panic`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![cfg_attr(no_std, no_std)]`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: edition:2018, run-rustfix, revisions: no_std std, [no_std]compile-flags: -C panic=abort
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^ HELP consider importing this struct`, and `^ ERROR cannot find type 'NonZero'`.
- Custom compile flags are part of the test surface and should be preserved when moving or minimizing the file.
