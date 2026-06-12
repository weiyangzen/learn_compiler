# Research: sources/rust-clippy/tests/ui/option_as_ref_cloned.rs

## Purpose

`sources/rust-clippy/tests/ui/option_as_ref_cloned.rs` is a Rust Clippy UI test for Option reference cloning patterns with direct alternatives. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `option_as_ref_cloned` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: Option reference cloning patterns with direct alternatives; focus area: Option::as_ref/as_mut plus cloned/copied chains.
- Lint configuration references: `clippy::option_as_ref_cloned, clippy::clone_on_copy`.
- Local declarations: fn items: main; macro items: cloned_recv.
- Embedded intent/regression comments include: `Don't lint when part of the expression is from a macro`.
- Special coverage signals: macro expansion coverage.

## Control Flow

`main` drives the primary diagnostic matrix; macro calls check span hygiene and suggestion applicability. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real option as ref cloned cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting macro-originated spans can make suggestions unsafe or misleading

## Test and Build Signals

Success signal: compiling this 25-line UI fixture under Clippy emits the expected `option_as_ref_cloned`-related diagnostics at 3 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from macro expansion coverage.
