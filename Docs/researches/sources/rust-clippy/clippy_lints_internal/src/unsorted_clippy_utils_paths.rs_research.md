# Research: sources/rust-clippy/clippy_lints_internal/src/unsorted_clippy_utils_paths.rs

## Purpose

This early internal lint checks that constants inside a nested `utils::paths` module are lexically sorted.

## Important APIs/Data Structures

It declares `UNSORTED_CLIPPY_UTILS_PATHS` and `UnsortedClippyUtilsPaths`. The pass stores only a transient `last_name: Option<String>` while walking module items.

## Control Flow

`check_crate` finds the top-level item named `utils`, requires it to be a loaded module, then finds its child module named `paths`. It iterates the path module's items in source order, compares each identifier string to the previous one, and emits a lint when the current name sorts before the previous name.

## Dependencies

The lint depends on Clippy's `span_lint`, `sym`, rustc AST crate/module/item forms, `EarlyContext`, and early lint pass traits.

## Integration Points

`lib.rs` registers it as an early pass. It is intended for Clippy source organization, specifically the `utils::paths` constants that provide path lookup definitions.

## Risks

The search is tied to a particular module nesting and loaded-module AST shape. It assumes all items in `utils::paths` have identifiers and are intended to participate in lexical ordering. It reports local inversions rather than producing a full sorted order.

## Test/Build Signals

Tests should include an out-of-order constant in `utils::paths` and unrelated modules that should not trigger. The build signal is successful AST matching against rustc's current `ItemKind::Mod` representation.
