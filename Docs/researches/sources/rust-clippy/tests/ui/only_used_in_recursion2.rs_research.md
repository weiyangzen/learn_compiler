# Research: sources/rust-clippy/tests/ui/only_used_in_recursion2.rs

## Purpose

`sources/rust-clippy/tests/ui/only_used_in_recursion2.rs` is a Rust Clippy UI test for parameters only used to recurse. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `only_used_in_recursion` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: parameters only used to recurse; focus area: recursive calls, receiver use, closures, traits, and generic contexts.
- Lint configuration references: `clippy::only_used_in_recursion`.
- Local declarations: fn items: _with_inner, inner, _with_closure, foo, only_let, method, overwritten_param, field_direct, field_deref, main; struct items: S; trait items: D, E.
- Compiletest directives: `no-rustfix`.
- Embedded intent/regression comments include: `Issue #8560`, `Issue #8782`.
- Special coverage signals: non-rustfix or unfixable diagnostics.

## Control Flow

`main` drives the primary diagnostic matrix; 1 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior; if/else branches cover positive and negative simplification cases. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real only used in recursion cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 102-line UI fixture under Clippy emits the expected `only_used_in_recursion`-related diagnostics at 5 inline marker(s). Additional build signals come from non-rustfix or unfixable diagnostics.
