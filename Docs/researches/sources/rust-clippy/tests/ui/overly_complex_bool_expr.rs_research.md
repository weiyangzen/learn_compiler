# Research: sources/rust-clippy/tests/ui/overly_complex_bool_expr.rs

## Purpose

`sources/rust-clippy/tests/ui/overly_complex_bool_expr.rs` is a Rust Clippy UI test for boolean expressions that are contradictory, tautological, or redundant. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `overly_complex_bool_expr` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: boolean expressions that are contradictory, tautological, or redundant; focus area: logical normalization and comparison pairs.
- Lint configuration references: `clippy::diverging_sub_expression, clippy::overly_complex_bool_expr, clippy::never_loop`.
- Local declarations: fn items: main, equality_stuff, check_expect, check_never_type.
- Embedded intent/regression comments include: `don't lint on cfgs`.
- Special coverage signals: lint expectation attributes.

## Control Flow

`main` drives the primary diagnostic matrix; loop constructs exercise break/continue and reachability paths. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real overly complex bool expr cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 54-line UI fixture under Clippy emits the expected `overly_complex_bool_expr`-related diagnostics at 5 inline marker(s). Allow attributes (2) suppress neighboring lints so this file remains focused on its target behavior. Expectation attributes (1) also verify that lint-level expectation handling remains compatible with this case. Additional build signals come from lint expectation attributes.
