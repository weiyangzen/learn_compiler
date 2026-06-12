# Research: sources/rust-clippy/tests/ui/never_loop_fixable.rs

## Purpose

`sources/rust-clippy/tests/ui/never_loop_fixable.rs` is a Rust Clippy UI test for loops that cannot execute more than once. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `never_loop` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: loops that cannot execute more than once; focus area: loop exits, breaks, returns, iterator reductions, and nested control flow.
- Lint configuration references: `clippy::iter_next_slice, clippy::needless_return, clippy::never_loop`.
- Local declarations: fn items: no_break_or_continue_loop, no_break_or_continue_loop_outer.

## Control Flow

for-loops exercise iterator/range behavior; loop constructs exercise break/continue and reachability paths; if/else branches cover positive and negative simplification cases. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real never loop cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its fixable naming/directives indicate rustfix output is part of the expected integration contract.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 21-line UI fixture under Clippy emits the expected `never_loop`-related diagnostics at 2 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior.
