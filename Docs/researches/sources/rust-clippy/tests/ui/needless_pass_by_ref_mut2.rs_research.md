# Research: sources/rust-clippy/tests/ui/needless_pass_by_ref_mut2.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_pass_by_ref_mut2.rs` is a Rust Clippy UI test for parameters typed `&mut` but used immutably. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_pass_by_ref_mut` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: parameters typed `&mut` but used immutably; focus area: function signatures, receiver use, alias analysis, async lowering, and trait method exceptions.
- Lint configuration references: `clippy::redundant_closure_call, clippy::needless_pass_by_ref_mut`.
- Local declarations: fn items: inner_async3, inner_async4, main, issue16267.
- Special coverage signals: async function coverage.

## Control Flow

`main` drives the primary diagnostic matrix; for-loops exercise iterator/range behavior; async functions check lowered futures without depending on runtime execution. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless pass by ref mut cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors async lowering can hide moves and borrows from simple syntactic checks embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 33-line UI fixture under Clippy emits the expected `needless_pass_by_ref_mut`-related diagnostics at 3 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from async function coverage.
