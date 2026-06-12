# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/path_resolution.rs

## Purpose

This file implements `DefMap` path resolution for Rust module/name resolution. It resolves `ModPath` values such as `foo::bar::Baz`, `crate::x`, `$crate::x`, `super::x`, absolute paths, imports, visibility paths, macro paths, extern-prelude names, and prelude names. The key distinction is that import and macro resolution can be provisional while the def map is still being built, so resolution can return "not yet fixed point" instead of a final failure.

## Important APIs and data structures

- `ResolveMode` distinguishes import resolution from other path resolution because edition 2015 and trait-item import handling differ.
- `ReachedFixedPoint` reports whether future def-map growth can still change an unresolved result.
- `ResolvePathResult` carries the `PerNs` result, optional unresolved segment index, fixed-point state, and `ResolvePathResultPrefixInfo`.
- `ResolvePathResultPrefixInfo` tracks whether resolution crossed into another crate and whether the resolved path was a qualified enum variant.
- `PerNs::filter_macro` filters macro namespace candidates by `MacroSubNs`.
- `DefMap::resolve_visibility` resolves `RawVisibility` into `Visibility` and adjusts block-def-map visibilities that would otherwise point outside the current block def map.

## Control flow

The main entry point is `DefMap::resolve_path_fp_with_macro`. It first resolves against the current def map, then, for block def maps, walks parent block contexts so block modules can inherit names from their parent module. When the original module is a proper module inside a block, it also checks preludes from the crate-level map without importing upper block items.

`resolve_path_fp_with_macro_single` handles the path prefix by `PathKind`: `$crate`, `crate`, edition-2015 plain/absolute imports, plain module lookup, `super`, and 2018-style absolute extern-prelude lookup. After the prefix, `resolve_remaining_segments` walks through module scopes, cross-crate def maps, enum variants, and partial associated-item-like paths. It filters each step by visibility from the original module.

Name lookup inside a module is ordered as legacy macro scope, module item scope plus builtins, extern prelude, macro-use prelude, and standard prelude. Separate helpers resolve only preludes for block inheritance and resolve the extern/macro-use preludes directly.

## Dependencies

This file depends on `hir_expand::mod_path`, `hir_expand::name`, `span::Edition`, `either`, and internal hir-def modules for `DefMap`, `LocalDefMap`, `ModuleId`, `ModuleDefId`, `PerNs`, item scopes, enum variant metadata, trait item metadata, and visibility.

## Integration points

It is called by def-map import collection, macro resolution, visibility lowering, and the higher-level `Resolver` facade. It also feeds `ResolvePathResultPrefixInfo` into type/value resolution so callers can know whether a result came from another crate or a qualified enum variant.

## Risks

The fixed-point flag is subtle: returning `Yes` too early can permanently miss names added by later imports or macro expansion, while returning `No` too broadly can cause unnecessary resolution loops. Block def-map handling is another risk because `self`, `super`, preludes, and visibility paths intentionally do not follow identical inheritance rules. Cross-crate resolution discards macro subnamespace expectations after the first segment, so callers must only rely on those filters for appropriate path shapes.

## Test/build signals

Coverage is primarily in `nameres/tests.rs`, `tests/globs.rs`, `tests/macros.rs`, and `tests/mod_resolution.rs`. Relevant cov-marks include enum variant imports, `$crate` self/other resolution, macro-use prelude behavior, and edition/prelude cases. Build signals are the `hir-def` crate tests and rust-analyzer name-resolution snapshot tests that compare `DefMap::dump` output.
