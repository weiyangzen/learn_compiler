# Research: sources/rust-clippy/tests/ui/needless_splitn.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_splitn.rs` is a Rust Clippy UI test for bounded split operations where unbounded split is enough. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_splitn` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: bounded split operations where unbounded split is enough; focus area: string split/splitn/rsplitn iterator use.
- Lint configuration references: `clippy::needless_splitn, clippy::iter_skip_next, clippy::iter_nth_zero, clippy::manual_split_once, clippy::msrv`.
- Local declarations: fn items: main, _question_mark, _test_msrv.
- Compiletest directives: `edition:2018`.
- Embedded intent/regression comments include: ``manual_split_once` MSRV shouldn't apply to `needless_splitn``.
- Special coverage signals: edition-specific behavior.

## Control Flow

`main` drives the primary diagnostic matrix. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless splitn cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use itertools::Itertools.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 59-line UI fixture under Clippy emits the expected `needless_splitn`-related diagnostics at 13 inline marker(s). Allow attributes (2) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from edition-specific behavior.
