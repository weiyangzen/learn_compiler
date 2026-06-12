# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/qualify_path.rs

## Purpose
Implements `qualify_path`, a quick fix that replaces unresolved or partially unresolved names with fully qualified paths. It also houses shared `QualifyCandidate` logic used by `qualify_method_call`.

## Important APIs/data structures
- `qualify_path(acc, ctx)` is the assist entry point.
- `QualifyCandidate` variants model rewrite shapes: `QualifierStart`, `UnqualifiedName`, `TraitAssocItem`, `TraitMethod`, and `ImplMethod`.
- `QualifyCandidate::qualify` applies a candidate-specific rewrite using an import path and target item.
- `qualify_fn_call` rewrites method-call syntax into function-call syntax with receiver insertion.
- `qualify_trait_method`, `find_trait_method`, and `item_as_trait` resolve trait-associated method cases.
- `find_importable_node`, `ImportCandidate`, and `LocatedImport` provide candidate discovery.
- `mod_path_to_ast_with_factory` converts HIR paths into AST paths for the current edition.

## Control flow
1. Uses auto-import analysis to find an importable node under the cursor, its syntax, and expected type context.
2. Searches for relative paths matching the import asset and rejects if no paths are found.
3. Classifies the import candidate into a `QualifyCandidate` rewrite shape.
4. Deduplicates proposed imports by import path.
5. Sorts candidates by auto-import relevance score, using expected type and current module when available.
6. Adds one grouped quick fix per proposed import path with a context-sensitive label.
7. On edit, creates a syntax editor and invokes `QualifyCandidate::qualify`, either replacing the original range directly or editing method-call syntax.

## Dependencies
- Depends on `handlers::auto_import::find_importable_node` and `relevance_score`.
- Depends on ide-db import assets, located imports, and module path rendering.
- Depends on HIR trait/item inspection for trait-associated items and methods.
- Depends on current edition to render paths with the right syntax.

## Integration points
- Registered as `AssistId::quick_fix("qualify_path")`.
- Uses grouped assists via `GroupLabel("Qualify <name>")` so multiple path choices appear together.
- Provides `QualifyCandidate` as a public crate-internal utility for `qualify_method_call`.
- Integrates with semantic diagnostics for unresolved names through quick-fix behavior.

## Risks
- Ranking and deduplication affect user-visible ordering when multiple imports are valid.
- Generic argument placement differs for unqualified names and qualifier-start completions.
- Trait associated item rewriting uses `<Type as Trait>::Item`, which must preserve qualifiers exactly.
- Method qualification must preserve receiver semantics, generic args, and argument ordering.
- Heavy reliance on auto-import assets means upstream changes in import discovery can alter availability.

## Test/build signals
- Tests are extensive and cover partial paths, unqualified names, qualifiers with generics, trait associated items, trait methods, method receiver modes, extern crates, edition-sensitive paths, expected-type relevance, macro-adjacent cases, and multiple candidates.
- Coverage markers distinguish candidate classes such as unqualified names, qualifier starts, trait assoc items, and trait methods.
