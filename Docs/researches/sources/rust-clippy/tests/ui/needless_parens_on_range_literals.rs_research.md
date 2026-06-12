# Research: sources/rust-clippy/tests/ui/needless_parens_on_range_literals.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_parens_on_range_literals.rs` is a Rust Clippy UI test for parenthesized range endpoints that do not need parens. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_parens_on_range_literals` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: parenthesized range endpoints that do not need parens; focus area: range syntax and literal expression parsing.
- Lint configuration references: `clippy::needless_parens_on_range_literals, clippy::almost_complete_range`.
- Local declarations: fn items: main.
- Compiletest directives: `edition:2018`.
- Special coverage signals: edition-specific behavior.

## Control Flow

`main` drives the primary diagnostic matrix. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless parens on range literals cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 20-line UI fixture under Clippy emits the expected `needless_parens_on_range_literals`-related diagnostics at 6 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from edition-specific behavior.
