# Research: sources/rust/compiler/rustc_mir_build/src/builder/expr/as_place.rs

## Purpose

`as_place.rs` lowers THIR expressions into MIR places and place builders. It handles local variables, fields, dereferences, indexing with bounds checks, type ascriptions, unsafe-binder projections, captured upvars, temporary fallback for non-place expressions, and fake borrows that protect index bounds checks.

## Important APIs and Data Structures

- `PlaceBase` is either a concrete MIR `Local` or an unresolved `Upvar` root.
- `PlaceBuilder` stores a base plus a vector of `PlaceElem`s and converts to `Place` once all projections are known.
- Upvar helpers include `convert_to_hir_projections_and_truncate_for_capture`, `find_capture_matching_projections`, `to_upvars_resolved_place_builder`, and `strip_prefix`.
- Builder APIs include `as_place`, `as_place_builder`, `as_read_only_place`, `expr_as_place`, `lower_captured_upvar`, `lower_index_expression`, `len_of_slice_or_array`, `bounds_check`, `add_fake_borrows_of_base`, and `read_fake_borrows`.

## Control Flow

`expr_as_place` strips scopes with `in_scope`, then recursively builds projections. Field access may add an enum downcast before a field projection. Deref adds `PlaceElem::Deref`. Indexing first lowers the base place, materializes the index into an immutable temporary, emits a bounds check, and then adds an index projection. Upvar references become unresolved `PlaceBase::Upvar` builders until projections are rich enough to resolve to a captured field.

For non-place expression categories, the builder creates a temporary with the expression's temporary scope and returns that temp as a place. Type ascriptions record canonical user type annotations and emit `AscribeUserType` statements. Slice length extraction emits either an array-length constant plus a fake read or pointer metadata operations for slices.

## Dependencies

This file depends on MIR place/projection/assert/fake-read types, THIR expression variants, HIR projection kinds for closure capture matching, type context and ADT metadata, region scope trees, local declarations, builder CFG helpers, and `Category`. It uses capture metadata from `Builder::upvars` and local lookup through `var_local_id`.

## Integration Points

Most expression lowering paths use `as_place` when reading, moving, borrowing, assigning, indexing, or matching. Match lowering uses `PlaceBuilder` so it can postpone upvar resolution and append pattern projections. Closure and coroutine capture logic relies on the HIR-projection matching here to find the field in the generated capture struct.

## Risks

The biggest hazards are correctness of upvar resolution and index lowering. Captured places may fail to resolve when precise capture is enabled and the final MIR does not need a read; callers must tolerate `try_to_place` returning `None` where allowed. Bounds checks must not be invalidated by later user code, so fake borrows must cover nested indexing and slice pointers. Temporary fallback must use the correct mutability and lifetime or borrow/drop behavior can change.

## Test/Build Signals

Signals include MIR and borrow-check tests for field/deref/index places, nested indexing side effects, array and slice bounds checks, fake borrows, type ascription statements, unsafe-binder projections, closure captures across editions, disjoint field captures, pattern matching inside closures, and read-only place lowering for shared borrows.
