# Research: sources/rust-clippy/tests/ui/needless_pass_by_ref_mut_2021.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_pass_by_ref_mut_2021.rs` is a Rust Clippy UI test for parameters typed `&mut` but used immutably. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_pass_by_ref_mut` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: parameters typed `&mut` but used immutably; focus area: function signatures, receiver use, alias analysis, async lowering, and trait method exceptions.
- Lint configuration references: `clippy::needless_pass_by_ref_mut`.
- Local declarations: fn items: get_mut_unchecked; struct items: Data.
- Compiletest directives: `edition: 2021`, `check-pass`.
- Embedded intent/regression comments include: `Unsafe functions should not warn.`.
- Special coverage signals: edition-specific behavior, unsafe-code coverage.

## Control Flow

top-level declarations compile under the `needless_pass_by_ref_mut` lint configuration. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless pass by ref mut cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

unsafe blocks and raw operations should not be rewritten past semantic boundaries

## Test and Build Signals

Success signal: compiling this 13-line UI fixture under Clippy emits the expected `needless_pass_by_ref_mut`-related diagnostics at 0 inline marker(s). Additional build signals come from edition-specific behavior, unsafe-code coverage.
