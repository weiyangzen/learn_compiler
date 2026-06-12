# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/outlives_suggestion.rs

## Purpose

`outlives_suggestion.rs` collects lifetime constraints discovered while reporting borrow-check region errors and emits consolidated help messages suggesting bounds such as `'a: 'b`, lifetime unification, or replacement with `'static`.

## Important APIs and Data Structures

- `OutlivesSuggestionBuilder` stores `constraints_to_add: BTreeMap<RegionVid, Vec<RegionVid>>`, mapping each region to regions it must outlive.
- `SuggestedConstraint` represents final advice as `Outlives`, `Equal`, or `Static`.
- `collect_constraint` records a failed outlives relation.
- `intermediate_suggestion` adds an immediate single-bound help to an active diagnostic when both regions have suggestable names.
- `add_suggestion` emits a final aggregate non-error diagnostic if multiple useful constraints were collected.
- `region_name_is_suggestable`, `region_vid_to_name`, and `compile_all_suggestions` filter internal or synthetic region names and collapse raw constraints into user-facing advice.

## Control Flow

Region error reporting calls `intermediate_suggestion` for the current diagnostic and then `collect_constraint`. After all region errors for a MIR body are processed, `add_suggestion` exits early for no constraints or one already-reported constraint. Otherwise it resolves region vids to `RegionName`s through `MirBorrowckCtxt::give_region_a_name`, discards unnameable/synthetic sources, prioritizes `'static` replacement if any outlived region is static, detects mutual constraints as equality suggestions, and groups remaining outlives bounds.

If exactly one aggregate suggestion remains, `add_suggestion` emits a single help diagnostic. If several remain, it emits a list under "the following changes may resolve your lifetime errors". The diagnostic sort span is moved to the MIR body end so it appears after the primary errors.

## Dependencies

The builder depends on `RegionVid`, `RegionName`, `RegionNameSource`, `ErrorConstraintInfo`, `MirBorrowckCtxt`, `rustc_errors::Diag`, `SmallVec`, and `FxIndexSet`. It relies on region naming logic in `region_name.rs` and is driven by `region_errors.rs`.

## Integration Points

This file is a support component for `MirBorrowckCtxt::report_region_errors`. It does not detect region failures itself; it converts region-error facts into user-facing suggestions and buffers non-error diagnostics through `MirBorrowckCtxt::buffer_non_error`.

## Risks

The file is deliberately conservative. It avoids many synthesized or closure/upvar/output names to prevent impossible suggestions, which can also suppress useful advice. Equality detection is based on reciprocal collected constraints and may be affected by duplicate or omitted constraints. The final aggregate skips single constraints because they should have been attached to the primary diagnostic; callers must preserve that ordering.

## Test and Build Signals

Useful signals include UI tests with multiple lifetime errors in one body, mutual lifetime constraints, required `'static`, named early/late lifetime params, and cases involving anonymous closure/upvar/output regions where suggestions should be suppressed. Build signals include compatibility with `RegionNameSource` variants and stable diagnostic ordering after primary region errors.
