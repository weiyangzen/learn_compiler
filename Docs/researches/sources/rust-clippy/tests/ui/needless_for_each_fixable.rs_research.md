# Research: sources/rust-clippy/tests/ui/needless_for_each_fixable.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_for_each_fixable.rs` is a Rust Clippy UI test for `.for_each` calls that should be ordinary `for` loops. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_for_each` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: `.for_each` calls that should be ordinary `for` loops; focus area: iterator adapter closures and rustfix suggestion boundaries.
- Lint configuration references: `clippy::needless_for_each, clippy::let_unit_value, clippy::match_single_binding, clippy::needless_return, clippy::uninlined_format_args`.
- Local declarations: fn items: should_lint, my_vec, should_not_lint, print, iter, main, let_desugar, do_something, single_expr, issue15256 and 1 more; struct items: MyStruct.
- Special coverage signals: unsafe-code coverage.

## Control Flow

`main` drives the primary diagnostic matrix; 1 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior; if/else branches cover positive and negative simplification cases; match expressions cover pattern-sensitive lint behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless for each cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::collections::HashMap.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its fixable naming/directives indicate rustfix output is part of the expected integration contract.

## Risks

diagnostic spans must stay aligned with the `//~` anchors unsafe blocks and raw operations should not be rewritten past semantic boundaries embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 160-line UI fixture under Clippy emits the expected `needless_for_each`-related diagnostics at 12 inline marker(s). Allow attributes (2) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from unsafe-code coverage.
