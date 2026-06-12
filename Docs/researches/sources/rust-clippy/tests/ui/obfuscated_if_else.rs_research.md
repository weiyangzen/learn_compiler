# Research: sources/rust-clippy/tests/ui/obfuscated_if_else.rs

## Purpose

`sources/rust-clippy/tests/ui/obfuscated_if_else.rs` is a Rust Clippy UI test for method chains that hide simple if/else logic. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `obfuscated_if_else` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: method chains that hide simple if/else logic; focus area: bool/Option combinators and readability-preserving rewrites.
- Lint configuration references: `clippy::obfuscated_if_else, clippy::unnecessary_lazy_evaluations, clippy::unit_arg, clippy::unused_unit, clippy::unwrap_or_default, clippy::useless_format`.
- Local declarations: fn items: main, issue11141, issue16288.

## Control Flow

`main` drives the primary diagnostic matrix; for-loops exercise iterator/range behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real obfuscated if else cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 96-line UI fixture under Clippy emits the expected `obfuscated_if_else`-related diagnostics at 24 inline marker(s). Allow attributes (2) suppress neighboring lints so this file remains focused on its target behavior.
