# Research: sources/rust-clippy/tests/ui/non_canonical_partial_ord_impl.rs

## Purpose

`sources/rust-clippy/tests/ui/non_canonical_partial_ord_impl.rs` is a Rust Clippy UI test for `PartialOrd` implementations on `Ord` types that are not canonical. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_canonical_partial_ord_impl` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: `PartialOrd` implementations on `Ord` types that are not canonical; focus area: comparison trait relationships and qualified method calls.
- Lint configuration references: `clippy::needless_return, clippy::non_canonical_partial_ord_impl`.
- Local declarations: fn items: cmp, partial_cmp, eq; struct items: A, B, C, D, E, Uwu, F, G, H, I and 3 more.
- Compiletest directives: `aux-build:proc_macro_derive.rs`.
- Embedded intent/regression comments include: `lint -- not an external macro`, `do not lint -- should skip external macros`, `do not lint -- should skip proc macros`.
- Special coverage signals: auxiliary crate builds, macro expansion coverage.

## Control Flow

1 nested module(s) isolate regression or namespace-sensitive cases; for-loops exercise iterator/range behavior; if/else branches cover positive and negative simplification cases; macro calls check span hygiene and suggestion applicability. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non canonical partial ord impl cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use proc_macros::inline_macros, use std::cmp::Ordering, use std::cmp::Ordering, use proc_macros::{external, with_span}; compiletest auxiliary crates: proc_macro_derive.rs; proc-macro support types or auxiliary macro expansion.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors macro-originated spans can make suggestions unsafe or misleading embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 295-line UI fixture under Clippy emits the expected `non_canonical_partial_ord_impl`-related diagnostics at 5 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from auxiliary crate builds, macro expansion coverage.
