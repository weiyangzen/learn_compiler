# Research: sources/rust-clippy/tests/ui/no_effect_async_fn.rs

## Purpose

`sources/rust-clippy/tests/ui/no_effect_async_fn.rs` is a Rust Clippy UI test for statements and expressions with no observable effect. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `no_effect` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: statements and expressions with no observable effect; focus area: expression statements, drops, operators, closures, async, replacements, and return contexts.
- Lint configuration references: `clippy::no_effect_underscore_binding`.
- Local declarations: fn items: bar, foo, num; struct items: Bar; trait items: AsyncTrait.
- Embedded intent/regression comments include: `Shouldn't lint `binding to `_` prefixed variable with no side-effect``.
- Special coverage signals: async function coverage.

## Control Flow

for-loops exercise iterator/range behavior; async functions check lowered futures without depending on runtime execution. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real no effect cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors async lowering can hide moves and borrows from simple syntactic checks

## Test and Build Signals

Success signal: compiling this 51-line UI fixture under Clippy emits the expected `no_effect`-related diagnostics at 4 inline marker(s). Additional build signals come from async function coverage.
