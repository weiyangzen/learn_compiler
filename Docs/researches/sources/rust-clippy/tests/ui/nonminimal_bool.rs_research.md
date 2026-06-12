# Research: sources/rust-clippy/tests/ui/nonminimal_bool.rs

## Purpose

`sources/rust-clippy/tests/ui/nonminimal_bool.rs` is a Rust Clippy UI test for boolean expressions that can be simplified. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `nonminimal_bool` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: boolean expressions that can be simplified; focus area: logical operators, equality predicates, methods returning booleans, and macro boundaries.
- Lint configuration references: `clippy::diverging_sub_expression, clippy::needless_ifs, clippy::redundant_pattern_matching, clippy::nonminimal_bool, clippy::useless_vec, clippy::bool_comparison`.
- Local declarations: fn items: main, equality_stuff, issue3847, issue4548, f, check_expect, issue9428, issue_10523, issue_10523_1, issue_10523_2 and 11 more; struct items: Foo, Expr, S; enum items: TyKind; static/const items: THRESHOLD; macro items: a.
- Compiletest directives: `no-rustfix: overlapping suggestions`.
- Embedded intent/regression comments include: `don't lint on cfgs`, `vvv Should not lint`, `vvv Should not lint (#10435 talks about a bug where it lints)`, `Should not lint`, `Should not warn!`, `https://github.com/rust-lang/rust-clippy/issues/13206`, and 1 more.
- Special coverage signals: non-rustfix or unfixable diagnostics, lint expectation attributes, macro expansion coverage.

## Control Flow

`main` drives the primary diagnostic matrix; 1 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior; if/else branches cover positive and negative simplification cases; macro calls check span hygiene and suggestion applicability. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real nonminimal bool cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting macro-originated spans can make suggestions unsafe or misleading embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 255-line UI fixture under Clippy emits the expected `nonminimal_bool`-related diagnostics at 31 inline marker(s). Allow attributes (5) suppress neighboring lints so this file remains focused on its target behavior. Expectation attributes (1) also verify that lint-level expectation handling remains compatible with this case. Additional build signals come from non-rustfix or unfixable diagnostics, lint expectation attributes, macro expansion coverage.
