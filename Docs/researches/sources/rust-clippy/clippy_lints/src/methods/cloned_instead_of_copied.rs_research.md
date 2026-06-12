# Research: sources/rust-clippy/clippy_lints/src/methods/cloned_instead_of_copied.rs

## Purpose
Detects `.cloned()` calls on `Option<&T>` or iterators over `&T` where `T: Copy`, suggesting `.copied()`.

## Important APIs/Data Structures
The entry point is `check`. It uses receiver type analysis for `Option` and `Iterator`, `get_iterator_item_ty`, `is_copy`, MSRV gates, and the lint span supplied by the caller.

## Control Flow
The check determines the inner item type from either an `Option` receiver or an iterator receiver, gated by the relevant MSRV for `.copied()`. If the item is `&T` and `T` is `Copy`, it emits a machine-applicable replacement of `cloned` with `copied`.

## Dependencies
Uses `clippy_utils` diagnostics, MSRV utilities, type helpers, and rustc diagnostic item/type APIs.

## Integration Points
Called by the methods dispatcher for `.cloned()` under `CLONED_INSTEAD_OF_COPIED`.

## Risks
MSRV gating is required because `.copied()` was stabilized separately for `Option` and iterators. Incorrect item-type extraction could suggest `.copied()` where it is not available or not equivalent.

## Test/Build Signals
Tests should cover `Option<&Copy>`, `Iterator<Item=&Copy>`, non-`Copy` types, MSRV below/above thresholds, non-standard cloned methods, and receiver references.
