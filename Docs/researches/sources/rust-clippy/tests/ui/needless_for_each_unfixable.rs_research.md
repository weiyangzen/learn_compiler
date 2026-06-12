# Research: sources/rust-clippy/tests/ui/needless_for_each_unfixable.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_for_each_unfixable.rs` is a Rust Clippy UI test for `.for_each` calls that should be ordinary `for` loops. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_for_each` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: `.for_each` calls that should be ordinary `for` loops; focus area: iterator adapter closures and rustfix suggestion boundaries.
- Lint configuration references: `clippy::needless_for_each, clippy::needless_return`.
- Local declarations: fn items: main, issue9912.
- Compiletest directives: `no-rustfix: overlapping suggestions`.
- Embedded intent/regression comments include: `This is unfixable because the closure includes `return`.`.
- Special coverage signals: non-rustfix or unfixable diagnostics, rustfix-applicable suggestions.

## Control Flow

`main` drives the primary diagnostic matrix; if/else branches cover positive and negative simplification cases. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless for each cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its fixable naming/directives indicate rustfix output is part of the expected integration contract. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 33-line UI fixture under Clippy emits the expected `needless_for_each`-related diagnostics at 3 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from non-rustfix or unfixable diagnostics, rustfix-applicable suggestions.
