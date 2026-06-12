# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/static_index.rs

## Purpose

This file builds a static, fully analyzed representation of source files for read-only code browsers and LSIF/SCIP-like export. It records files, semantic tokens, hovers, documentation, definitions, references, monikers, folds, and inlay hints.

## Important APIs/data structures

- `StaticIndex<'a>` owns indexed files, a `TokenStore`, references to `Analysis`/`RootDatabase`, and a definition-to-token map.
- `StaticIndexedFile` stores a file id, folding ranges, inlay hints, and token ranges linked to `TokenId`.
- `TokenStaticData` stores documentation, hover, definition ranges, definition bodies, references, moniker, display name, signature, and symbol kind.
- `ReferenceData` marks each reference range and whether it is the definition range.
- `VendoredLibrariesConfig` controls whether vendored library files under a workspace root are included.

## Control flow

`StaticIndex::compute` attaches the database, enumerates all modules from all crates, filters out ordinary library source roots unless vendored inclusion applies, deduplicates original files, and calls `add_file` per file. `add_file` collects folds and inlay hints with a fixed configuration, parses the file, establishes display/hover configuration, creates a module token for the whole file when possible, then walks every syntax token. For each token, `get_definitions` descends through macro mappings and asks `IdentClass` for definitions. Each definition is interned into `TokenStore`; all occurrences append `ReferenceData` and file-local token-range links.

## Dependencies

The file depends on `Analysis` services for folding and inlay hints, HIR semantic classification, navigation upmapping, hover rendering, documentation, monikers, crate/module enumeration, and source-root metadata. It also uses syntax token walking and fixture configuration for deterministic analysis settings.

## Integration points

Static index consumers can iterate `StaticIndex.files` for per-file ranges and `TokenStore` for semantic data. `def_to_moniker` and `def_to_kind` connect IDE definitions to external code-navigation formats. `TryToNav` converts definitions to source ranges, while hover and documentation data are shared with editor features.

## Risks

The function intentionally unwraps folding and inlay-hint results, so index construction assumes those analysis calls succeed. Token data is keyed by `Definition`; definitions with context-sensitive substitutions are not fully represented despite `get_definitions` returning substitutions. Macro descent is noted as a weird area by a FIXME and can affect range attribution. Large workspaces may pay substantial cost because hover, docs, inlay hints, and references are collected eagerly.

## Test/build signals

The in-file tests validate range discovery, definition mapping, reference mapping, multi-crate definitions, vendored-library inclusion/exclusion, field initialization references, and derives. Helper assertions compare annotated fixture ranges against generated token/reference data.
