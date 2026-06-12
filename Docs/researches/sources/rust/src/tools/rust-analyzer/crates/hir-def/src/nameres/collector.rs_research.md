# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/collector.rs

## Purpose

`nameres/collector.rs` is the core implementation of module-level name resolution and item-level macro expansion. It seeds crate or block modules, collects raw item-tree items into `DefMap` scopes, resolves imports and macros in a fixed-point loop, handles proc macro exports, propagates glob imports, and records diagnostics.

## Important APIs and Data Structures

- `collect_defs` is the entry point called from `nameres.rs`.
- `DefCollector` owns the mutable `DefMap`, `LocalDefMap`, dependency map, unresolved import and macro queues, glob import graph, cfg options, proc macro expanders, skipped/active attribute state, unresolved extern crate set, module directories, and deferred builtin derive state.
- `ModCollector` walks one module's `ItemTree` and interns module definitions, functions, ADTs, traits, impls, consts, statics, extern blocks, uses, macros, and child modules.
- `Import`, `ImportSource`, `ImportDirective`, and `PartialResolvedImport` model pending and partially resolved `use` trees.
- `MacroDirective` and `MacroDirectiveKind` model pending function-like, derive, and attribute macro expansion work.
- `DeferredBuiltinDerive` records builtin derive fast-path work until the owning ADT is interned.

## Control Flow

`collect_defs` builds dependency/proc-macro inputs, creates a `DefCollector`, seeds either the crate root or a block item tree, then calls `collect`. Seeding processes crate attributes such as `recursion_limit`, `crate_type`, `no_core`, `no_std`, `feature`, and `register_tool`, fills the extern prelude, injects the standard/core prelude, and recursively collects root items.

`DefCollector::resolution_loop` alternates import resolution and macro resolution until both reach a fixed point, then falls back to reseeding items with unresolved attributes by ignoring the unresolved attribute and collecting the item normally. `resolve_imports` resolves `use` paths and records plain, type-only, prelude, enum glob, module glob, and cross-crate glob imports. `resolve_macros` resolves pending macro directives, constructs macro call ids, records macro invocations, tracks derive helpers, handles builtin derives, skips disabled proc macro expansion with diagnostics, and collects macro-expanded item trees.

`ModCollector::collect` processes extern crates first in crate roots so `#[macro_use] extern crate` is available early, then walks items. It resolves attributes before item collection, pushes child modules for inline or out-of-line modules, resolves module files through `ModDir`, defines macro_rules and macro 2.0 macros, exports proc macro functions, and interns normal item definitions into the current module scope.

## Dependencies

This file depends on crate graph data from `base_db`, cfg evaluation, `hir_expand` macro and attribute APIs, builtin macro lookup, `ItemTree`, `MacroRulesLoc`, `Macro2Loc`, `ProcMacroLoc`, item interning locations, `PerNs`, `ItemScope`, `Visibility`, `ModDir`, `path_resolution`, `attr_resolution`, `diagnostics`, `proc_macro` parsing, and `crate_def_map` for dependency and prelude resolution.

## Integration Points

`collector.rs` is the main writer of `DefMap` contents consumed by path resolution, HIR lowering, macro expansion tests, diagnostics, completion, and proc macro mapping. It integrates module file resolution, crate attributes, macro expansion, derive helper visibility, cfg-disabled diagnostics, extern prelude behavior, and visibility-aware import propagation.

## Risks

The fixed-point loop can get stuck if imports or macros keep producing unstable state; `FIXED_POINT_LIMIT` is the safety guard. Glob import propagation is recursive and guarded by `GLOB_RECURSION_LIMIT`, but visibility upgrades and shadowing are subtle. Attribute macro fallback intentionally ignores unresolved attributes for UX, which can hide real macro effects. Proc macro export handling must keep functions visible inside the defining crate while censoring non-proc exports at the crate root. Builtin derive deferral must be cleared when intervening attributes make the fast path invalid.

## Test and Build Signals

Important signals are `hir-def` name-resolution tests, macro expansion integration tests, proc macro tests, module resolution diagnostics, cfg/unconfigured-code diagnostics, and the local collector tests for macro expansion stopping and crate attributes. Performance and cancellation behavior matter too because this file runs during salsa query evaluation for every crate and block def map.
