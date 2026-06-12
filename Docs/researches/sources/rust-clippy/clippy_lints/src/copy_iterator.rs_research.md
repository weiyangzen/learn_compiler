# Research: sources/rust-clippy/clippy_lints/src/copy_iterator.rs

## Purpose
This file implements `COPY_ITERATOR`, a pedantic lint that reports `Iterator` implementations for types that are also `Copy`.

## Important APIs and Data Structures
- `CopyIterator` is a stateless late lint pass.
- `check_item` inspects impl items with a trait reference.
- `is_copy(cx, ty)` determines whether the implementing type is `Copy`.

## Control Flow
For each item, the pass matches trait impls, obtains the self type from `tcx.type_of(item.owner_id)`, checks whether that type is `Copy`, and verifies that the implemented trait is the diagnostic item `Iterator`. If all conditions match, it emits a note suggesting `IntoIterator` instead.

## Dependencies
The file uses `clippy_utils::ty::is_copy` and `span_lint_and_note`. Rustc dependencies include HIR impl items, late lint context, and the `Iterator` diagnostic symbol.

## Integration Points
This standalone lint pass integrates with rustc trait resolution through the impl's trait def ID. It emits `COPY_ITERATOR` diagnostics at the impl span.

## Risks
Some `Copy` iterators may be intentional and correct, especially small value-state iterators. The lint is pedantic and advisory. It does not inspect actual iterator behavior, only the implemented trait and `Copy` status.

## Test and Build Signals
Tests should cover `Copy` and non-`Copy` iterator types, derived `Copy`, generic `Copy` bounds, inherent impls, non-Iterator trait impls, and diagnostic item resolution. Build signals are mainly changes to rustc impl item shape or `is_copy` semantics.
