# Research: sources/rust/src/tools/clippy/clippy_utils/src/paths.rs

## Purpose
This file provides Clippy's hardcoded path-resolution helpers for types, values, and macros that do not have diagnostic items. It maps symbolic path segments to `DefId`s, supports multiple crate versions and inherent impl items, and exposes cached `PathLookup` constants for common external crate APIs.

## Important APIs/Data Structures
- `PathNS` selects type, value, macro, field, or arbitrary namespace matching.
- `PathLookup` stores a namespace, static symbol path, and `OnceLock<Vec<DefId>>` cache. Its methods include `get`, `only`, `matches`, `matches_path`, and `matches_ty`.
- `type_path!`, `value_path!`, and `macro_path!` build `PathLookup` values from `sym` segments.
- Public lookup constants cover futures, itertools, parking_lot/lock_api, regex, serde, tokio, lazy_static, and once_cell symbols.
- `lookup_path_str`, `lookup_path`, and `find_crates` are the main resolver entry points.

## Control Flow
`lookup_path` rejects empty or single-segment paths, then looks up matching crates by root symbol and also primitive inherent impl bases for primitive roots such as `bool`, `str`, integer types, and pointer pseudo-roots. For each base, `lookup_with_base` walks intermediate segments through the type namespace and resolves the final segment in the requested namespace. Final lookup also checks inherent impl children of the current base.

Local definitions are resolved through HIR nodes in `local_item_child_by_name`, handling modules, `use` items, impls, traits, struct fields, and enum variants. Non-local definitions use `tcx.module_children`, associated item lists, and def-kind namespace checks. `find_crates` lazily builds a global name-to-crate `DefId` map including the local crate and dependencies.

## Dependencies
The module depends heavily on rustc HIR/type APIs: `TyCtxt`, `LateContext`, `DefKind`, `Res`, namespaces, `LocalDefId`, `HasTyCtxt`, and primitive `SimplifiedType` lookup. It depends on `crate::res::MaybeQPath` for matching source paths and on `crate::sym` for interned symbols.

## Integration Points
Lint code uses `PathLookup` constants to avoid repeated string-based path resolution and to compare HIR paths or ADT types against known external APIs. `ty::InteriorMut` also uses `lookup_path_str` to resolve configuration-specified ignore paths. The exported macros are also used by tests and internal lint code to declare additional path lookups.

## Risks
Hardcoded paths can become stale when upstream crates rename, re-export, or reorganize APIs. `OnceLock` caches are keyed only by the `PathLookup` value, so they assume a stable compiler session context for a process. `PathNS::Arbitrary` intentionally returns the first available namespace and should stay limited to callers where exact namespace is irrelevant. Local and non-local child lookup paths are not identical, so edge cases around imports, fields, and associated items can diverge.

## Test/Build Signals
The file has no local test module. Signals come from Clippy build coverage, internal path tests in dependent crates, and UI tests for lints that rely on these path constants. Useful checks include `no_std`/`no_core` behavior for `only`, multiple crate-version resolution, inherent associated methods, primitive inherent methods, imported local items, struct fields, and enum variants.
