# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/auto_import.rs

## Purpose
This file implements rust-analyzer's auto-import assist for unresolved paths, unresolved methods/associated items that need trait imports, and simple identifier patterns. It searches candidate imports, ranks them by relevance, and inserts `use` items according to the active import configuration.

## Important APIs/Data Structures
- `auto_import(acc, ctx)` is the public handler that finds import assets, searches candidates, ranks/deduplicates them, and registers grouped quick fixes.
- `find_importable_node(ctx)` recognizes `ast::Path`, `ast::MethodCallExpr`, and simple `ast::IdentPat` contexts, returning `ImportAssets`, the syntax node under the caret, and an optional expected type.
- `relevance_score(ctx, import, expected, current_module)` scores imports using expected-type compatibility and module distance.
- `module_distance_heuristic` computes distance by comparing module paths to root and adding crate-boundary cost.
- It relies on `ImportAssets`, `ImportCandidate`, `LocatedImport`, `TraitImportCandidate`, `ImportScope`, and insert-use helpers.

## Control Flow
The handler reads import path configuration, determines the importable syntax node, and asks `ImportAssets::search_for_imports` for possible imports. It rejects empty results, finds the insertion scope, sorts and deduplicates candidates by import path, then sorts again by descending `relevance_score`. For each candidate it registers an assist that creates a syntax editor over the import scope and calls either `insert_use_with_editor` or `insert_use_as_alias_with_editor`. Trait-associated candidates get both normal and `as _` import options, with underscore imports preferred for traits whose metadata requests that style.

Expected-type inference is local and limited: it checks active function parameters and let initializers/patterns. Relevance gives a very high score to exact type matches, a smaller high score to unifiable types, then penalizes distant modules or long paths.

## Dependencies
The handler depends heavily on `hir` and `ide_db` import infrastructure, including semantic module/type data, active parameter analysis, path-to-AST conversion, and structured use insertion. It uses `either::Either`, `syntax::match_ast`, and local assist grouping.

## Integration Points
Auto-import integrates with rust-analyzer diagnostics and assists as a `quick_fix("auto_import")`. It respects user configuration for import prefix, granularity, and use insertion style. It also shares `find_importable_node` at `pub(super)` visibility for nearby assist logic.

## Risks
Ranking quality depends on partial expected-type inference and a heuristic module distance, so valid imports may appear in a surprising order. Deduplication by path intentionally ignores namespace differences. Trait import suggestions must balance normal imports and `as _`, and incorrect preference can create noisy or less idiomatic results. Import insertion must preserve configured grouping and avoid invalid scopes.

## Test/Build Signals
The test module is extensive and uses `check_assist`, `check_assist_by_label`, `check_assist_not_applicable`, and target checks. Tests exercise unresolved paths, trait methods and associated items, expected-type relevance, import grouping/configuration, negative cases such as parameters, and alias-style trait imports.
