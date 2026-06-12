# Research: sources/rust-clippy/tests/ui/needless_doc_main.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_doc_main.rs` is a Rust Clippy UI test for documentation examples with unnecessary `fn main` wrappers. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_doc_main` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: documentation examples with unnecessary `fn main` wrappers; focus area: doc comments and fenced Rust examples.
- Lint configuration references: `clippy::needless_doctest_main`.
- Local declarations: fn items: main, is, bad_doctests, fun, no_false_positives, issue_6022; static/const items: ANSWER.
- Embedded intent/regression comments include: `This should lint`, `With an explicit return type it should lint too`, ````edition2015`, `This should, too.`, `This shouldn't lint because main is async:`, ````edition2018`, and 2 more.
- Special coverage signals: nightly feature gates, async function coverage.

## Control Flow

`main` drives the primary diagnostic matrix; for-loops exercise iterator/range behavior; async functions check lowered futures without depending on runtime execution. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless doc main cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors async lowering can hide moves and borrows from simple syntactic checks embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 138-line UI fixture under Clippy emits the expected `needless_doc_main`-related diagnostics at 4 inline marker(s). Additional build signals come from nightly feature gates, async function coverage.
