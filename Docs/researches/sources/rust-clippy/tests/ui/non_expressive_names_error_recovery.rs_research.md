# Research: sources/rust-clippy/tests/ui/non_expressive_names_error_recovery.rs

## Purpose

`sources/rust-clippy/tests/ui/non_expressive_names_error_recovery.rs` is a Rust Clippy UI test for identifier names that are too short or visually unclear. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_expressive_names` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: identifier names that are too short or visually unclear; focus area: local bindings, function parameters, fields, and recovery after syntax errors.
- Lint configuration references: `clippy::expected`.
- Local declarations: fn items: aa; struct items: Aa.
- Embedded intent/regression comments include: `https://github.com/rust-lang/rust-clippy/issues/12302`.

## Control Flow

top-level declarations compile under the `non_expressive_names` lint configuration. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non expressive names cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::marker::PhantomData.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 10-line UI fixture under Clippy emits the expected `non_expressive_names`-related diagnostics at 1 inline marker(s).
