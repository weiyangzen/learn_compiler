# Research: sources/rust-clippy/tests/ui/neg_cmp_op_on_partial_ord.rs

## Purpose

`sources/rust-clippy/tests/ui/neg_cmp_op_on_partial_ord.rs` is a Rust Clippy UI test for negated comparisons on partially ordered values. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `neg_cmp_op_on_partial_ord` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: negated comparisons on partially ordered values; focus area: float/PartialOrd comparisons and NaN-sensitive logic.
- Lint configuration references: `clippy::unnested_or_patterns, clippy::match_like_matches_macro, clippy::neg_cmp_op_on_partial_ord`.
- Local declarations: fn items: main.
- Embedded intent/regression comments include: `--- Should not trigger ---`, `--- regression tests ---`, `Issue 2856: False positive on assert!()`, `The macro always negates the result of the given comparison in its`, `external macro there was no chance to do anything about it which led`, `to an exempting of all external macros.`.

## Control Flow

`main` drives the primary diagnostic matrix; for-loops exercise iterator/range behavior; match expressions cover pattern-sensitive lint behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real neg cmp op on partial ord cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::cmp::Ordering.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting macro-originated spans can make suggestions unsafe or misleading embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 67-line UI fixture under Clippy emits the expected `neg_cmp_op_on_partial_ord`-related diagnostics at 4 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior.
