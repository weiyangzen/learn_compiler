# Research: sources/rust-clippy/tests/ui/needless_return_with_question_mark.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_return_with_question_mark.rs` is a Rust Clippy UI test for `return expr?` forms that can be `expr` propagation. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_return_with_question_mark` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: `return expr?` forms that can be `expr` propagation; focus area: question-mark propagation in return statements.
- Lint configuration references: `clippy::needless_return, clippy::no_effect, clippy::unit_arg, clippy::useless_conversion, clippy::diverging_sub_expression, clippy::let_unit_value, clippy::needless_return_with_question_mark, clippy::unneeded`.
- Local declarations: fn items: a, b, c, main, issue11616, issue11982, foo, from, issue11982_no_conversion, general_return and 5 more; struct items: Error.
- Compiletest directives: `aux-build:proc_macros.rs`.
- Embedded intent/regression comments include: `Issue #11765`, `Should not lint`.
- Special coverage signals: auxiliary crate builds, macro expansion coverage, async function coverage.

## Control Flow

`main` drives the primary diagnostic matrix; 2 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior; if/else branches cover positive and negative simplification cases; match expressions cover pattern-sensitive lint behavior; async functions check lowered futures without depending on runtime execution; macro calls check span hygiene and suggestion applicability. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless return with question mark cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

compiletest auxiliary crates: proc_macros.rs; proc-macro support types or auxiliary macro expansion.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting macro-originated spans can make suggestions unsafe or misleading async lowering can hide moves and borrows from simple syntactic checks embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 167-line UI fixture under Clippy emits the expected `needless_return_with_question_mark`-related diagnostics at 5 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from auxiliary crate builds, macro expansion coverage, async function coverage.
