# Research: sources/rust-clippy/clippy_utils/src/paths.rs

## Purpose
This module provides reusable resolution of known crate/type/function/macro paths to `DefId`s. It centralizes hardcoded paths that Clippy still needs when diagnostic items are unavailable.

## Important APIs/data structures
`PathNS` selects type, value, macro, field, or arbitrary namespaces. `PathLookup` wraps a static symbol path with a `OnceLock<Vec<DefId>>` cache and exposes `get`, `only`, `matches`, `matches_path`, and `matches_ty`. The `type_path!`, `value_path!`, and `macro_path!` macros build static lookups. Public functions include `lookup_path_str`, `lookup_path`, and `find_crates`.

## Control flow
`lookup_path` splits the root symbol from the rest, finds matching crates and primitive inherent impl roots, then walks child names with `lookup_with_base`. Traversal resolves intermediate segments in the type namespace, then resolves the final segment in the requested namespace and also searches inherent impl items for methods. Local items are resolved through HIR item/module/associated-item data; external items use `module_children`, associated item lists, and `DefKind`.

## Dependencies
The module depends on rustc HIR and ty APIs: `TyCtxt`, `LateContext`, `DefId`, `DefKind`, namespaces, module children, inherent impls, primitive `SimplifiedType`, and source symbols. It also uses `crate::res::MaybeQPath` and `crate::sym`.

## Integration points
Lint implementations use the exported static `PathLookup`s for external crates such as `regex`, `tokio`, `serde`, `itertools`, and `once_cell`. Type utilities and type-certainty repair logic also call path lookup for diagnostic or user-configured path matching.

## Risks
Path lookup is documented as expensive, so uncached dynamic calls should remain rare. Multiple versions of a crate or multiple inherent impls can legitimately produce multiple `DefId`s. `PathLookup::only` is intended for stable stdlib paths and debug-asserts that assumption. Local `use` resolution and arbitrary namespace behavior are intentionally limited.

## Test/build signals
The macros are exported for tests and internal lints, but this file has no local test module. Validation is mainly compile-time API compatibility and downstream lint tests that depend on exact path matching.
