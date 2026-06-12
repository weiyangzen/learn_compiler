# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/cast_slice_from_raw_parts.rs

## Purpose
This file implements `CAST_SLICE_FROM_RAW_PARTS`, suggesting `ptr::slice_from_raw_parts` when code creates a slice reference with `slice::from_raw_parts` and immediately casts or coerces it to a raw slice pointer.

## Important APIs/data structures
`RawPartsKind` distinguishes immutable and mutable slice constructors. `raw_parts_kind` maps diagnostic item `DefId`s to that enum. The file exposes `check` for explicit casts and `check_implicit_cast` for adjustment-driven raw-pointer coercions.

## Control flow
The explicit check requires a raw slice pointer target, a call to `slice::from_raw_parts` or `_mut`, matching syntax contexts, and the pointer-slice MSRV. It extracts pointer and length snippets and suggests `std` or `core` pointer slice construction depending on crate mode. The implicit check uses type adjustments to find an auto-borrow to a raw slice pointer outside explicit casts and emits the same replacement.

## Dependencies
It depends on rustc HIR calls, path resolution, type adjustments, raw pointer and slice type matching, Clippy MSRV constants, no-std detection, parent expression lookup, and diagnostics.

## Integration points
`casts/mod.rs` calls `check` inside explicit casts and `check_implicit_cast` for all expressions when the MSRV permits pointer slice raw parts.

## Risks
The lint must preserve mutability and choose `std` versus `core` correctly. Macro contexts and implicit adjustments are sensitive; the code avoids expanded spans for implicit cases and requires matching contexts for explicit suggestions.

## Test/build signals
Tests should cover immutable and mutable constructors, explicit casts, implicit coercions, no-std crates, macro context suppression, MSRV gating, and correct `std::ptr`/`core::ptr` paths.
