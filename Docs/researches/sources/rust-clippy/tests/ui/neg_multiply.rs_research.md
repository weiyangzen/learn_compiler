# Research: sources/rust-clippy/tests/ui/neg_multiply.rs

## Purpose

`sources/rust-clippy/tests/ui/neg_multiply.rs` is a Rust Clippy UI test for multiplication by negative one. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `neg_multiply` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: multiplication by negative one; focus area: arithmetic simplification and precedence.
- Lint configuration references: `clippy::neg_multiply, clippy::no_effect, clippy::unnecessary_operation, clippy::precedence`.
- Local declarations: fn items: mul, main, float, nested; struct items: X, Y.

## Control Flow

`main` drives the primary diagnostic matrix; for-loops exercise iterator/range behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real neg multiply cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::ops::Mul.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 97-line UI fixture under Clippy emits the expected `neg_multiply`-related diagnostics at 17 inline marker(s). Allow attributes (2) suppress neighboring lints so this file remains focused on its target behavior.
