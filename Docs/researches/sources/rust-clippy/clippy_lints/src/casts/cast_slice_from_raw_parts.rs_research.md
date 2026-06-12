# Research: sources/rust-clippy/clippy_lints/src/casts/cast_slice_from_raw_parts.rs

## Purpose

`cast_slice_from_raw_parts.rs` implements `CAST_SLICE_FROM_RAW_PARTS`, replacing casts of `slice::from_raw_parts` results with the raw-pointer slice constructors.

## Important APIs/Data Structures

Entries are `check(cx, expr, cast_expr, cast_to, msrv)` for explicit casts and `check_implicit_cast(cx, expr)` for implicit references to raw slice pointers. Internal `RawPartsKind` distinguishes immutable and mutable constructors, and `raw_parts_kind` maps diagnostic names.

## Control Flow

`check` recognizes calls to `slice_from_raw_parts` or `slice_from_raw_parts_mut` whose result is cast to a raw slice pointer, verifies context and MSRV, then suggests `ptr::slice_from_raw_parts` or `_mut`. `check_implicit_cast` handles adjustment-based cases where a reference to a slice from raw parts is implicitly borrowed as a raw pointer.

## Dependencies

Dependencies include Clippy diagnostics, MSRV helpers, source snippets, parent-expression lookup, no-std detection, rustc HIR calls and paths, type adjustments, diagnostic names, and type APIs.

## Integration Points

The casts dispatcher calls explicit checks inside cast handling and implicit checks for all expressions when `PTR_SLICE_RAW_PARTS` is available.

## Risks

Risks include no-std path selection, macro context, mutability selection, and implicit adjustment recognition. The lint must preserve pointer constness and constructor mutability.

## Test/Build Signals

Build signals are successful use of diagnostic items for slice raw-parts functions. Tests should cover immutable and mutable raw parts, explicit casts, implicit raw pointer coercions, std and no-std paths, context mismatches, and MSRV gating.
