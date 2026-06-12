# Research: sources/rust-clippy/tests/ui/non_canonical_clone_impl.rs

## Purpose

`sources/rust-clippy/tests/ui/non_canonical_clone_impl.rs` is a Rust Clippy UI test for manual `Clone` implementations on `Copy` types that are not canonical. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_canonical_clone_impl` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: manual `Clone` implementations on `Copy` types that are not canonical; focus area: Clone/Copy impl bodies and receiver returns.
- Lint configuration references: `clippy::clone_on_copy, clippy::assigning_clones, clippy::implicit_return, clippy::needless_return, clippy::non_canonical_clone_impl`.
- Local declarations: fn items: clone, clone_from; struct items: A, B, C, D, E, F, Uwu, N, G, H.
- Compiletest directives: `aux-build:proc_macro_derive.rs`.
- Embedded intent/regression comments include: `lint non-external macro`, `do not lint external macros`, `do not lint proc macros`, `Don't lint `return *self` under `implicit_return``.
- Special coverage signals: auxiliary crate builds, macro expansion coverage.

## Control Flow

2 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior; if/else branches cover positive and negative simplification cases; macro calls check span hygiene and suggestion applicability. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non canonical clone impl cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use proc_macros::inline_macros, use proc_macros::{external, with_span}; compiletest auxiliary crates: proc_macro_derive.rs; proc-macro support types or auxiliary macro expansion.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting macro-originated spans can make suggestions unsafe or misleading embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 197-line UI fixture under Clippy emits the expected `non_canonical_clone_impl`-related diagnostics at 7 inline marker(s). Allow attributes (3) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from auxiliary crate builds, macro expansion coverage.
