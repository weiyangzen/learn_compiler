# Research: sources/rust/src/tools/clippy/clippy_utils/src/res.rs

## Purpose
This file defines small extension traits that normalize how Clippy utilities extract HIR ids, path resolutions, and definition ids from many rustc data shapes. It is a convenience layer over HIR `QPath`, resolved `Path`, `Res`, `DefId`, `AdtDef`, and `Ty`.

## Important APIs/Data Structures
- `HasHirId` abstracts `HirId` access for raw `HirId` and `&Expr`.
- `MaybeTypeckRes` exposes optional `TypeckResults` and guarded `ty_based_def` lookup.
- `MaybeQPath<'a>` extracts `QPath` plus lookup `HirId` from expressions, pattern expressions, HIR types, patterns, and options; it provides `res`, name-filtered resolution, segment-returning resolution, typeless resolution, and type-relative definition helpers.
- `MaybeResPath<'a>` handles already resolved paths and offers `basic_res`, `res_local_id`, and `res_local_id_and_ident`.
- `MaybeDef` abstracts `opt_def_id`, `opt_def`, diagnostic/lang item checks, impl type lookup, parent lookup, constructor parent lookup, and associated item parent lookup.

## Control Flow
Type-dependent lookup is intentionally guarded. `MaybeTypeckRes::ty_based_def` checks that the queried node belongs to the active typeck body; debug builds assert on wrong-body or missing-definition lookups, while release builds return `None` so lints can silently avoid bad diagnostics.

`MaybeQPath` distinguishes `QPath::Resolved` from `QPath::TypeRelative`. Resolved paths use the embedded `Path.res`; type-relative paths consult typeck results with the path node's `HirId`. Typeless variants only accept paths without an explicit self type or with inferred self type. `MaybeResPath` rejects type-relative paths entirely and is limited to direct resolved paths. `MaybeDef` implementations either return an existing `DefId`/kind pair or derive one from ADT/type/resolution wrappers.

## Dependencies
The file depends on rustc HIR definitions, path and pattern nodes, `LateContext`, `TypeckResults`, `HasTyCtxt`, `AdtDef`, `Ty`, `Binder`, and `EarlyBinder`. It has no dependencies on source text or MIR.

## Integration Points
Many utilities import these traits to write generic code over `Expr`, `QPath`, `Path`, `Res`, `Ty`, or optional wrappers. `paths::PathLookup::matches_path`, `ty::expr_sig`, and `usage::local_used_in` are examples of consumers in the listed files.

## Risks
The extension traits can hide whether a lookup is type-dependent or directly resolved, so callers must choose `MaybeQPath` versus `MaybeResPath` carefully. Wrong-body typeck lookups are debug assertions but silent `None` in release builds, which avoids ICEs but can suppress lints. Typeless resolution exists specifically for trait items and can be wrong if used on paths where explicit self type matters.

## Test/Build Signals
There is no local test module. Compile-time type checking covers trait implementations against rustc HIR API changes. Behavioral signals come from downstream lints that match paths, associated items, constructors, locals, diagnostic items, and lang items.
