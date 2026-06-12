# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/doc_links/tests.rs

## Purpose
This file is the regression suite for documentation link resolution and rewriting in the `ide::doc_links` module.

## Important APIs/Data Structures
- `check_external_docs` verifies `analysis.external_docs` web and local URLs.
- `check_rewrite` resolves the definition under `$0`, rewrites its docs, and checks markdown output.
- `check_doc_links` extracts intra-doc definitions, resolves them, converts them to navigation targets, and compares annotated fixture ranges.
- `def_under_cursor` and `node_to_def` map fixture syntax nodes to `(docs, Definition)` pairs.

## Control Flow
Tests build analysis fixtures, locate a definition or cursor position, invoke doc-link APIs, and assert exact URLs or navigation ranges. The resolver path generally goes through `extract_definitions_from_docs`, `docs.find_ast_range`, `resolve_doc_path_for_def`, and `TryToNav`.

## Dependencies
The file depends on `expect-test`, HIR `Semantics`, `ide_db` documentation and definitions, `itertools`, syntax AST matching, `fixture`, and the production doc link functions.

## Integration Points
It validates both editor-facing "Open Docs" and internal markdown rewriting used by documentation rendering. Fixture annotations make it an integration test across parser, HIR resolution, docs range maps, navigation targets, and crate metadata.

## Risks
Exact URL expectations bake in rustdoc naming conventions, docs.rs fallback behavior, stable/nightly channel strings, Windows path normalization, and sysroot layout. Changes in rustdoc URL policy or crate origin handling can require many updates.

## Test/Build Signals
The suite covers builtin types, crates, std docs, structs, fields, functions, trait and impl assoc items, modules, reexports, macro exports, inner docs, html root URLs, path links, reference-style markdown, anchors, and associated item fragments. Focused signal: `cargo test -p ide doc_links`.
