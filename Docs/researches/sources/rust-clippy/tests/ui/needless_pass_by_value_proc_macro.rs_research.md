# Research: sources/rust-clippy/tests/ui/needless_pass_by_value_proc_macro.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_pass_by_value_proc_macro.rs` is a Rust Clippy UI test for parameters passed by value though borrowing would suffice. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_pass_by_value` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: parameters passed by value though borrowing would suffice; focus area: ownership, Copy/drop behavior, public API boundaries, and macro/proc-macro contexts.
- Lint configuration references: `clippy::needless_pass_by_value`.
- Local declarations: fn items: foo, bar, baz.
- Compiletest directives: ` check-pass`.

## Control Flow

top-level declarations compile under the `needless_pass_by_value` lint configuration. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless pass by value cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use proc_macro::TokenStream; proc-macro support types or auxiliary macro expansion.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

macro-originated spans can make suggestions unsafe or misleading

## Test and Build Signals

Success signal: compiling this 23-line UI fixture under Clippy emits the expected `needless_pass_by_value`-related diagnostics at 0 inline marker(s).
