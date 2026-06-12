# Research: sources/rust-clippy/tests/ui/octal_escapes.rs

## Purpose

`sources/rust-clippy/tests/ui/octal_escapes.rs` is a Rust Clippy UI test for ambiguous octal-like string escapes. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `octal_escapes` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: ambiguous octal-like string escapes; focus area: byte/string literal escape parsing.
- Lint configuration references: `clippy::octal_escapes`.
- Local declarations: fn items: main.
- Compiletest directives: `no-rustfix: overlapping suggestions`.
- Special coverage signals: non-rustfix or unfixable diagnostics.

## Control Flow

`main` drives the primary diagnostic matrix. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real octal escapes cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 36-line UI fixture under Clippy emits the expected `octal_escapes`-related diagnostics at 11 inline marker(s). Additional build signals come from non-rustfix or unfixable diagnostics.
