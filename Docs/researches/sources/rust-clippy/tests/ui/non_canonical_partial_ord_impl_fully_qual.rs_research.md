# Research: sources/rust-clippy/tests/ui/non_canonical_partial_ord_impl_fully_qual.rs

## Purpose

`sources/rust-clippy/tests/ui/non_canonical_partial_ord_impl_fully_qual.rs` is a Rust Clippy UI test for `PartialOrd` implementations on `Ord` types that are not canonical. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_canonical_partial_ord_impl` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: `PartialOrd` implementations on `Ord` types that are not canonical; focus area: comparison trait relationships and qualified method calls.
- Lint configuration references: `clippy::non_canonical_partial_ord_impl`.
- Local declarations: fn items: cmp, partial_cmp; struct items: A, B.
- Compiletest directives: `no-rustfix`.
- Embedded intent/regression comments include: `NOTE: This suggestion is wrong, as `Ord` is not in scope. But this should be fine as it isn't`.
- Special coverage signals: non-rustfix or unfixable diagnostics.

## Control Flow

for-loops exercise iterator/range behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non canonical partial ord impl cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::cmp::{self, Eq, Ordering, PartialEq, PartialOrd}, use std::option::Option::{self, Some}, use std::todo.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 54-line UI fixture under Clippy emits the expected `non_canonical_partial_ord_impl`-related diagnostics at 2 inline marker(s). Additional build signals come from non-rustfix or unfixable diagnostics.
