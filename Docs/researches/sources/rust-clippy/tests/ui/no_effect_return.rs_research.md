# Research: sources/rust-clippy/tests/ui/no_effect_return.rs

## Purpose

`sources/rust-clippy/tests/ui/no_effect_return.rs` is a Rust Clippy UI test for statements and expressions with no observable effect. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `no_effect` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: statements and expressions with no observable effect; focus area: expression statements, drops, operators, closures, async, replacements, and return contexts.
- Lint configuration references: `clippy::unused_unit, clippy::no_effect`.
- Local declarations: fn items: a, b, c, d, e, f, g, h, i, j.
- Compiletest directives: `no-rustfix: overlapping suggestions`.
- Embedded intent/regression comments include: `function call, so this won't trigger `no_effect`. not an issue with this change, but the`.
- Special coverage signals: non-rustfix or unfixable diagnostics, async function coverage.

## Control Flow

async functions check lowered futures without depending on runtime execution. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real no effect cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::ops::ControlFlow.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors async lowering can hide moves and borrows from simple syntactic checks embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 94-line UI fixture under Clippy emits the expected `no_effect`-related diagnostics at 9 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from non-rustfix or unfixable diagnostics, async function coverage.
