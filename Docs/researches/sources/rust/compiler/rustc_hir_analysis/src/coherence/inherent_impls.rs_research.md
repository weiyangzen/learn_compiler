# Research: sources/rust/compiler/rustc_hir_analysis/src/coherence/inherent_impls.rs

## Purpose

`inherent_impls.rs` collects all inherent impl blocks in the current crate and builds queryable maps from nominal local types or simplified primitive/incoherent types to their inherent impl `DefId`s. It also validates where inherent impls are allowed.

## Important APIs/Data Structures

- `crate_inherent_impls(tcx, ())` returns an arena-allocated `CrateInherentImpls` plus any collection error.
- `crate_inherent_impls_validity_check` exposes only the validation result.
- `crate_incoherent_impls(tcx, SimplifiedType)` returns incoherent impls bucketed by simplified self type.
- `inherent_impls(tcx, ty_def_id)` returns inherent impls for one local type definition.
- `InherentCollect` owns `TyCtxt` and the accumulating `CrateInherentImpls`.

## Control Flow

Collection scans `tcx.hir_free_items()` and processes only inherent impls. The self type is normalized by peeling free aliases and pattern-type wrappers before dispatch. Local ADTs, foreign types, and trait-object principals are mapped directly by local type def id. Nonlocal nominal targets are rejected unless internal `rustc_attrs` are enabled and the target carries `RustcHasIncoherentInherentImpls`; then each associated item must carry `RustcAllowIncoherentImpl` and the impl is stored in the simplified incoherent map.

Primitive self types are allowed only in the core coherence crate or through the same internal incoherent attributes; otherwise they emit primitive-type inherent impl errors. Inherent impls for bare dyn without a principal, params, projections, inherent aliases, and opaques are rejected with targeted diagnostics, while already erroneous self types are ignored to avoid cascades.

## Dependencies

The file depends on HIR free-item iteration, definition kinds, type-of queries, alias peeling, fast-reject `SimplifiedType`, feature gates, internal rustc attributes, associated item lookup, and `crate::errors`.

## Integration Points

`coherence/mod.rs` registers the collection and lookup queries. Method lookup and other compiler phases request `tcx.inherent_impls(def_id)` rather than scanning the crate. Overlap checking in `inherent_impls_overlap.rs` consumes these maps for nominal types, and `crate_inherent_impls_validity_check` is forced by analysis to report invalid impl locations.

## Risks

The map is crate-wide and cheaply recomputed, but changing keying or alias peeling can alter method lookup. Nonlocal and primitive inherent impls are intentionally restricted except for compiler-internal incoherent impl hooks; loosening those checks would undermine coherence. Simplified-type bucketing must agree with later incoherent lookup or methods on primitives/nonlocal lang items can be missed.

## Test/Build Signals

Build signals are successful provider registration and construction of `CrateInherentImpls`. Test signals should cover local ADT/foreign/dyn-principal inherent impls, primitive impls inside and outside core coherence, nonlocal impl diagnostics, type-alias notes, rejected projection/opaque/param self types, pattern-type peeling, internal incoherent attribute paths, and lookup through `tcx.inherent_impls` and `tcx.crate_incoherent_impls`.
