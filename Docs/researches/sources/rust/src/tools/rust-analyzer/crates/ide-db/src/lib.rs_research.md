# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/lib.rs

## Purpose
This crate root defines rust-analyzer IDE database state and publicly exposes the `ide-db` modules. `RootDatabase` combines source storage, crate graph data, HIR databases, symbol search support, line indexes, and utility types shared by IDE features.

## Important APIs/data structures
`RootDatabase` is a salsa database with storage, files, crates map, and nonce. Public aliases include `FilePosition`, `FileRange`, `FileId`, hash map/set re-exports, and base DB re-exports. `line_index` is a tracked/interned query returning `Arc<LineIndex>`. `SymbolKind` classifies IDE symbols and maps from HIR macro/module definitions. `SnippetCap` safely represents snippet support. `Ranker` scores syntax tokens. `Severity` and `MiniCore` provide diagnostic/test support types.

## Control flow
`RootDatabase::new` initializes salsa storage, empty all-crates state, crate graph builder, proc macro settings, library/local root inputs, proc-attr macro expansion flag, and query LRU placeholders. `SourceDatabase` methods delegate to shared `Files` storage while preserving salsa durability. Cloning shares file and crate-map arcs but clones salsa storage. `line_index` interns the file ID, reads file text, and builds a line index lazily.

## Dependencies
The crate root wires `base_db`, `hir`, `salsa`, `line_index`, `span`, `triomphe::Arc`, rustc hash types, generated lint modules, and many local public modules.

## Integration points
Almost every IDE feature depends on `RootDatabase` for semantic queries, source text, crate topology, symbol indexes, and file/range aliases. Test fixture construction and cache priming also depend on it.

## Risks
`ManuallyDrop` around salsa storage is performance-motivated and must remain correct for clone/drop behavior. Several LRU adjustment functions are currently disabled for the salsa transition. `SymbolKind` mappings must track HIR enum evolution.

## Test/build signals
There are no local tests in this file. The entire crate build and downstream IDE test suite exercise module exports, database construction, source updates, line index queries, and symbol classification.
