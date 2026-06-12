# Research: sources/rust-clippy/clippy_lints/src/casts/cast_slice_different_sizes.rs

## Purpose

`cast_slice_different_sizes.rs` implements `CAST_SLICE_DIFFERENT_SIZES`, warning when raw slice pointers are cast between element types of different sizes without adjusting the length.

## Important APIs/Data Structures

The entry point is `check(cx, expr, msrv)`. Helpers include `is_child_of_cast`, `get_raw_slice_ty_mut`, `expr_cast_chain_tys`, and the `CastChainInfo` structure with the leftmost cast, starting slice type, and final slice type.

## Control Flow

`check` ignores casts that are children of a larger cast chain, then analyzes the outermost chain to find raw pointers to slices at both ends. If source and target element layout sizes differ, neither is zero-sized, and `PTR_SLICE_RAW_PARTS` is available, it warns that the count is not adjusted and suggests `core::ptr::slice_from_raw_parts(_mut)(ptr as *const/*mut T, ..)` with a length placeholder.

## Dependencies

Dependencies include Clippy diagnostics, MSRV helpers, source snippets, rustc AST mutability, HIR expressions and parent nodes, layout queries, type APIs, and the parent lint constant.

## Integration Points

The casts dispatcher calls this on every expression after explicit cast handling, allowing it to inspect full chains rather than only the current cast.

## Risks

Risks include placeholder suggestions requiring human length adjustment, layout-query failures, ZST behavior, and nested cast chains. The child-of-cast guard avoids duplicate diagnostics for each cast in a chain.

## Test/Build Signals

Build signals are successful layout-query integration. Tests should cover direct and chained slice pointer casts, equal and different element sizes, mutable and const pointers, ZST elements, child-cast suppression, and MSRV gating.
