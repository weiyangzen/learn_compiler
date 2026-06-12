# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/linked_list.rs

## Purpose
This helper implements the `LINKEDLIST` lint by warning on type use of `std::collections::LinkedList`, suggesting that `VecDeque` is usually preferable.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, hir_ty, def_id) -> bool`. It only checks whether `def_id` is the `LinkedList` diagnostic item.

## Control Flow
If the type definition ID resolves to `LinkedList`, the helper emits a lint with help text. Otherwise it returns false.

## Dependencies
It depends on rustc `DefId`, Clippy diagnostic item matching through `sym::LinkedList`, and basic diagnostic helpers.

## Integration Points
`types/mod.rs` calls this helper while visiting non-body path types, subject to exported API configuration.

## Risks
The lint is intentionally opinionated and may flag rare legitimate linked-list workloads. It does not inspect usage patterns, only type references.

## Test/Build Signals
Tests should cover direct `LinkedList` type paths, aliases/imports resolving to the diagnostic item, non-LinkedList collections, and exported API gating through the parent pass. Build risk is minimal.
