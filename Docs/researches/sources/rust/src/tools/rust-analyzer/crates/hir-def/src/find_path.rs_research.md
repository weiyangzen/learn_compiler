# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/find_path.rs

## Purpose

`find_path.rs` implements the algorithm that finds a usable Rust path from one module to a target item. It accounts for current scope, prelude, enum variants, crate roots, dependency import maps, sysroot preferences, visibility, reexports, path prefixes, instability, and block-module constraints.

## Important APIs and Data Structures

- Public API: `find_path(db, item, from, prefix_kind, ignore_local_imports, cfg) -> Option<ModPath>`.
- `PrefixKind` selects plain paths, `self`-style prefixed paths, or crate-absolute paths.
- Internal `FindPathCtx` stores database, config, origin module/crate/root, def map, local-import behavior, std-item flag, and a fuel counter.
- `Stability` and `Choice` rank candidate paths by stable/unstable status, prelude preference, segment count, and text length.
- Core helpers include `find_path_inner`, `find_path_for_module`, `find_in_scope`, `find_in_prelude`, `calculate_best_path`, `find_in_sysroot`, `find_in_dep`, `calculate_best_path_local`, and `find_local_import_locations`.

## Control Flow

`find_path` short-circuits builtin types and forces plain paths for block-module items, then initializes context and calls `find_path_inner`. The inner search first handles modules specially, tries names already in scope when allowed, checks the prelude, routes enum variants through their parent enum, and then searches candidates. Local items are searched through visible local import locations; upstream items are searched through dependency `ImportMap`s; sysroot items prefer `std` or `core` depending on no-std configuration and can fall back through all dependencies.

Module path search handles crate roots, extern prelude aliases, `self`/`super`/`crate`, prelude modules, and recursive local/import-map search. `Choice::try_select` chooses the best candidate while honoring stability, prelude preference, shorter segment count, and shorter text length. A fuel counter prevents runaway recursion through reexport cycles.

## Dependencies

The algorithm depends on `base_db::Crate` metadata and crate origins, `hir_expand::mod_path::ModPath`/`PathKind`, names, `DefDatabase`, `ImportMap`, `ItemInNs`, `DefMap`, `ModuleId`, `ModuleDefId`, `FindPathConfig`, and visibility checks.

## Integration Points

This file feeds IDE features that need to insert imports or qualify paths. It consumes `ImportMap::of` for dependency exports and local `DefMap` scopes for same-crate paths. Tests in the same file use fixture path resolution to verify that the found path can name the same item from the cursor module under all prefix/local-import combinations.

## Risks

Path selection is policy-heavy: changing ranking can alter generated imports across the IDE. Visibility, doc-hidden, unstable, prelude-shadowing, extern-prelude aliasing, and no-std/std preference all interact. Block modules deliberately avoid forced `self`/`crate` prefixes for inner items. Reexport cycles require fuel and visited sets to avoid nontermination.

## Test/Build Signals

The large internal test suite covers same/sub/super/crate modules, renamed external crates, partial imports, reexports, preludes and shadowed preludes, private imports, import cycles, std/core/alloc preferences, builtin types, inner items, extern crate aliases, doc-hidden and unstable filtering, config flags, maximum segment length, and regression cases such as recursive pub mod reexports and long std paths over short extern paths.
