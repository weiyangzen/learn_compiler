# Research: sources/rust/compiler/rustc_middle/src/ty/region.rs

## Purpose

This file defines the `TyCtxt`-specialized region wrapper used by rustc's type system. It wraps interned `RegionKind<'tcx>` values in `Region<'tcx>`, provides constructors for the major lifetime categories, computes region type flags, and defines metadata structures for early-bound and late-bound region parameters.

The file makes `Region<'tcx>` the preferred API over raw `RegionKind<'tcx>` so callers can share interned lifetime values, reuse pre-interned common regions, and expose standard folding, flag, and name behavior.

## Important APIs and Data Structures

- `RegionKind<'tcx> = rustc_type_ir::RegionKind<TyCtxt<'tcx>>`.
- `Region<'tcx>(Interned<'tcx, RegionKind<'tcx>>)` is the pass-by-value interned region handle.
- Constructors include `new_early_param`, `new_bound`, `new_canonical_bound`, `new_late_param`, `new_var`, `new_placeholder`, `new_error`, `new_error_misc`, `new_error_with_message`, and `new_from_kind`.
- `Region` implements `rustc_type_ir::inherent::IntoKind`, `rustc_type_ir::Flags`, and `rustc_type_ir::inherent::Region<TyCtxt<'tcx>>`.
- Utility methods include `kind`, `get_name`, `get_name_or_anon`, `is_named`, `is_error`, `is_static`, `is_erased`, `is_bound`, `is_placeholder`, `bound_at_or_above_binder`, `type_flags`, `is_param`, `is_free`, `is_var`, `as_var`, and `opt_param_def_id`.
- `EarlyParamRegion` stores an early-bound region parameter index and symbol name.
- `LateParamRegion` stores a scope `DefId` and `LateParamRegionKind`.
- `LateParamRegionKind` distinguishes anonymous late params, named-anonymous params for printing, named AST lifetimes, and closure environment lifetimes.

## Control Flow

Region construction routes through specific constructors so common values can be reused. Anonymous bound regions and canonical anonymous bounds consult pre-interned lifetime arrays in `tcx.lifetimes`; region variables also reuse pre-interned `re_vars` when available. `new_from_kind` matches raw `RegionKind` and delegates to the appropriate constructor, returning canonical singleton values for `'static` and erased regions.

`Flags::outer_exclusive_binder` returns the next outer binder for bound regions and `INNERMOST` for all other lifetime categories. `type_flags` matches each `RegionKind` and combines `TypeFlags` such as `HAS_FREE_REGIONS`, `HAS_FREE_LOCAL_REGIONS`, `HAS_RE_INFER`, `HAS_RE_PLACEHOLDER`, `HAS_RE_PARAM`, `HAS_RE_BOUND`, `HAS_CANONICAL_BOUND`, `HAS_RE_ERASED`, and `HAS_RE_ERROR`.

Name and classification helpers match the region kind. Early params use their stored symbol if not `'_`; bound, late, and placeholder regions delegate to their bound/late kind; `'static` returns the static lifetime symbol; inference, erased, and error regions are anonymous for user-facing naming.

`LateParamRegionKind::from_bound` maps liberated bound region kinds to late-param kinds, preserving anonymous indices so multiple anonymous liberated lifetimes do not collapse into one indistinguishable value.

## Dependencies

The file depends on `rustc_type_ir` for the generic region model and `RegionVid`, `rustc_data_structures::intern::Interned` for storage, `rustc_span` symbols and diagnostics, `rustc_errors::MultiSpan`, and `TyCtxt` lifetime interners. It also uses stable hashing and encoding/decoding derives for region parameter metadata.

## Integration Points

`Region<'tcx>` is consumed throughout type checking, borrow checking, trait solving, folding/visiting, diagnostics, and pretty printing. Its `TypeFlags` implementation feeds cached type information and fast queries about free, inference, placeholder, bound, erased, and error regions. Error constructors integrate with diagnostic context by registering delayed bugs when an error region is created without an already reported error. `opt_param_def_id` connects region values back to generic parameter definitions for diagnostics and analyses.

## Risks

Interning and pre-interned reuse must preserve identity and flag behavior. Incorrect flags can break fast-path logic in folding, visiting, or solver code. Bound-region binder accounting in `outer_exclusive_binder` and `bound_at_or_above_binder` must align with the rest of the De Bruijn machinery. Late anonymous region liberation is a diagnostic-sensitive area: losing the anonymous index can make distinct lifetimes print or compare as the same parameter. Constructing `ReError` without a real diagnostic risks masking compiler bugs, which is why delayed-bug helpers exist.

## Test and Build Signals

The file contains 64-bit static size assertions for `RegionKind` and `WithCachedTypeInfo<RegionKind>`. UI tests involving lifetime diagnostics, higher-ranked bounds, placeholder lifetimes, closure environment lifetimes, anonymous `'_`, and error recovery are the main behavioral signals. Type-system tests that assert flags, folding behavior, or region variable handling can expose incorrect classification or interning changes.
