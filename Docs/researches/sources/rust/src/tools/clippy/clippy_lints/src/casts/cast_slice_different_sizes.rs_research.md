# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/cast_slice_different_sizes.rs

## Purpose
This file implements `CAST_SLICE_DIFFERENT_SIZES`, warning when raw slice pointers are cast between element types of different sizes without updating slice length metadata.

## Important APIs/data structures
`CastChainInfo` records the left-most cast, starting raw slice type, and final raw slice type. `get_raw_slice_ty_mut` extracts `TypeAndMut` for `*const [T]` or `*mut [T]`. `expr_cast_chain_tys` analyzes nested cast chains.

## Control flow
The check ignores casts that are children of another cast so only the full chain is linted. It extracts start and end slice element types, queries their layouts, compares element sizes, and requires non-zero differing sizes plus an MSRV supporting `ptr::slice_from_raw_parts`. It suggests rebuilding the slice pointer with `core::ptr::slice_from_raw_parts(_mut)` and a placeholder length.

## Dependencies
It depends on rustc HIR parent lookup, raw pointer and slice types, layout queries, MSRV constants, Clippy source snippets, and diagnostics.

## Integration points
`casts/mod.rs` calls this for every expression, outside the explicit `ExprKind::Cast` block, so it can see and consolidate cast chains.

## Risks
The suggested length is necessarily a placeholder because the correct element count depends on runtime byte length. Layout failures or ZSTs suppress linting. Nested block/cast shape handling must avoid duplicate reports.

## Test/build signals
Tests should cover direct and chained raw slice casts, equal-size element casts, ZSTs, mutable targets, method MSRV, and suggestion placeholders.
