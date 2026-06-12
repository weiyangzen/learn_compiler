# Research: sources/rust-clippy/tests/ui/nonminimal_bool_methods_unfixable.rs

## Purpose

`sources/rust-clippy/tests/ui/nonminimal_bool_methods_unfixable.rs` is a Rust Clippy UI test for boolean expressions that can be simplified. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `nonminimal_bool` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: boolean expressions that can be simplified; focus area: logical operators, equality predicates, methods returning booleans, and macro boundaries.
- Lint configuration references: `clippy::nonminimal_bool`.
- Local declarations: fn items: issue_13436, main.
- Compiletest directives: `no-rustfix`.
- Special coverage signals: non-rustfix or unfixable diagnostics.

## Control Flow

`main` drives the primary diagnostic matrix. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real nonminimal bool cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its fixable naming/directives indicate rustfix output is part of the expected integration contract. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 12-line UI fixture under Clippy emits the expected `nonminimal_bool`-related diagnostics at 2 inline marker(s). Additional build signals come from non-rustfix or unfixable diagnostics.
