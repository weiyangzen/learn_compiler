# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/helpers.rs

## Purpose
This file is a small collection of high-level IDE helper routines that do not belong to a narrower feature module. It converts HIR paths into syntax paths, chooses syntax tokens at offsets, walks file-level definitions, checks lint group membership, decides whether a crate is editable, and resolves a token to a single `Definition`.

## Important APIs/data structures
The public APIs are `item_name`, `pick_best_token`, `pick_token`, `mod_path_to_ast`, `mod_path_to_ast_with_factory`, `visit_file_defs`, `lint_eq_or_in_group`, `is_editable_crate`, and `get_definition`. The key data types are HIR `ItemInNs`, `ModPath`, `Crate`, `ModuleDef`, IDE `Definition`, and syntax `ast::Path`/`SyntaxToken`. `mod_path_to_ast_with_factory` is the editor-aware variant used where a `SyntaxFactory` must own generated nodes.

## Control flow
Path conversion first emits leading segments based on `hir::PathKind` (`self`, repeated `super`, `crate`, absolute marker), then appends displayed path segments using the target edition. `visit_file_defs` maps a file to its module, breadth-first visits declarations, expands inline submodule declarations, emits impl blocks, and separately emits legacy macros while avoiding duplicate exported root macros. `get_definition` descends through exact macro expansions and returns only when token classification produces exactly one definition.

## Dependencies
The module depends on `base_db::SourceDatabase`, HIR semantic wrappers, `span` file/edition IDs, syntax AST builders, generated lint metadata, and local `defs::IdentClass`/`Definition`.

## Integration points
Import insertion, path transformation, assists, completion, and diagnostics can reuse these helpers when they need path syntax generation or token-to-definition resolution. `is_editable_crate` integrates with source-root metadata to avoid edits to library roots.

## Risks
Path display is edition-sensitive and relies on `display_no_db`; wrong edition selection can produce invalid raw identifiers. `visit_file_defs` handles inline modules but not arbitrary expansion forms beyond legacy macros. `get_definition` intentionally ignores ambiguous tokens, which can hide useful definitions in macro-heavy code.

## Test/build signals
There are no local tests in this file. Coverage is expected through downstream IDE feature tests that call path generation, definition lookup, lint checks, and editable-crate guards.
