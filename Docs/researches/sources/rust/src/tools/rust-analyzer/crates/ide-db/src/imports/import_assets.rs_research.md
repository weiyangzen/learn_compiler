# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/imports/import_assets.rs

## Purpose
This file computes import candidates for unresolved paths, fuzzy path completion, simple identifier patterns, unresolved method calls, and trait-associated item accesses. It bridges semantic context, item search, trait applicability, and path construction to produce `LocatedImport` values that later import insertion code can turn into `use` edits.

## Important APIs/data structures
`ImportPathConfig` controls no-std, prelude, and absolute path preference. `ImportCandidate` distinguishes ordinary paths, trait associated items, and trait methods. `TraitImportCandidate` stores receiver type plus requested associated item name. `PathImportCandidate` stores unresolved qualifier segments, requested name, trailing path segments, and definition-kind filters. `NameToImport` models exact, prefix, and fuzzy matching. `ImportAssets` owns the candidate syntax node and containing module. `LocatedImport` carries the final import path, item to import, original matched item, and `CompleteInFlyimport`.

## Control flow
Factory methods build assets from syntax and semantic resolution, returning `None` when the path or method is already resolvable. `search_for_imports` and `search_for_relative_paths` create `FindPathConfig`, collect current-scope definitions, then dispatch to ordinary path search or trait-item search. Ordinary path search queries `items_locator`, filters by syntactic definition kind, computes an accessible `ModPath`, and validates unresolved qualifiers or trailing path segments. Trait search gathers candidate associated items by name, filters out already related/in-scope traits, narrows by receiver autoderef fingerprints and trait impl availability, then asks HIR method/path candidate iteration to confirm applicability.

## Dependencies
The module depends heavily on HIR (`Semantics`, `Module`, `Type`, `TraitImpls`, `ItemInNs`, `FindPathConfig`), syntax AST nodes, `items_locator`, `FxIndexSet`/`FxHashMap`, `itertools`, and `smallvec`.

## Integration points
It feeds completion fly-imports, assists that qualify or import paths, and import edit resolution. `item_for_path_search` normalizes associated items to the trait or impl self type to support path lookup.

## Risks
There are FIXME notes around visibility validation, richer associated item imports, trait associated types with deeper trailing segments, and noisy completion from assoc-item indexing. Fuzzy matching behavior is permissive and context filtering must remain precise to avoid irrelevant imports.

## Test/build signals
No tests live in this file. Behavior is exercised indirectly by completion/import assist tests and by `insert_use` tests once a located import is converted to syntax.
