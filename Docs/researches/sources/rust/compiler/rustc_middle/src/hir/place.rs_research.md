# Research: sources/rust/compiler/rustc_middle/src/hir/place.rs

## Purpose

This file defines an HIR-level representation of memory places: base locations plus projections. It mirrors the idea of `rustc_middle::mir::Place` but is usable before MIR construction and for HIR-based analyses such as pattern/place handling.

## Important APIs and Data Structures

- `PlaceBase`: identifies the root of a place as an rvalue, static item, local `HirId`, or closure upvar.
- `ProjectionKind`: describes access from a base: `Deref`, `Field(FieldIdx, VariantIdx)`, `Index`, `Subslice`, `OpaqueCast`, or `UnwrapUnsafeBinder`.
- `Projection<'tcx>`: stores the type after a projection and its kind.
- `Place<'tcx>`: stores `base_ty`, `base`, and ordered `Vec<Projection<'tcx>>`.
- `PlaceWithHirId<'tcx>`: pairs a `Place` with the expression or pattern `HirId` producing it.
- Methods: `PlaceWithHirId::new`, `Place::deref_tys`, `Place::ty`, and `Place::ty_before_projection`.

All place structures derive encoding/decoding, stable hashing, and type folding/visiting where appropriate.

## Control Flow

Constructors or analyses build a `Place` from a base type/base and push projections as field, deref, index, or other access operations are recognized. `Place::ty` returns the last projection type or the base type when there are no projections. `ty_before_projection` indexes either the base type or the previous projection's result. `deref_tys` walks projections in reverse and yields the type immediately before each dereference.

## Dependencies

The file depends on ABI indices (`FieldIdx`, `VariantIdx`), HIR IDs, type representations (`Ty<'tcx>`, `UpvarId`), and rustc derive macros for stable hashing, type encoding, decoding, folding, and visiting.

## Integration Points

HIR analyses that need place structure can use this representation before lowering to MIR. Stable hashing and type encoding make it suitable for query results or cached data. Upvar and local HIR references connect closure capture and pattern analysis to typed place information.

## Risks

The projections vector must remain type-consistent: each projection's `ty` should be the type after applying that projection, or `ty`, `deref_tys`, and `ty_before_projection` will report misleading data. `ty_before_projection` panics on an out-of-range index. `OpaqueCast` is noted as unused with `-Znext-solver`, so solver-mode changes may affect consumers.

## Test and Build Signals

Type-checking and HIR analysis tests involving derefs, fields, indexes, subslices, closure upvars, opaque casts, and unsafe binder unwrapping provide behavioral coverage. Query encoding/stable-hash compile tests validate the derives.
