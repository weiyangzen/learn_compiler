# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/syntax_editor.rs

## Purpose
Defines deferred structural syntax editing. It records edits against a detached immutable root and produces a `SyntaxEdit` after conflict handling, mapping, and annotation propagation.

## Important APIs/data structures
`SyntaxEditor` stores `root`, pending `Change`s, annotations, and a `SyntaxFactory`. Editing APIs include `insert`, `insert_all`, whitespace-aware insert variants, `delete`, `delete_all`, `replace`, `replace_with_many`, `replace_all`, `merge`, `deleted`, and `finish`. `SyntaxEdit` exposes old/new roots, changed elements, annotations, and `find_element`. `Position`, `SyntaxAnnotation`, `Change`, and `ChangeKind` model edit targets and operations.

## Control flow
`new` clones the root if needed to ensure a detached immutable tree. Edit calls append `Change`s with debug ancestry checks. Whitespace helpers synthesize local trivia. `finish` delegates application to `edit_algo::apply_edits`.

## Dependencies
Uses rowan text ranges, `rustc_hash`, local syntax types, AST traits, `IndentLevel`, `SyntaxFactory`, and submodules `edit_algo`, `edits`, and `mapping`.

## Integration points
Higher-level AST edit helpers and assists use this module. It re-exports `GetOrCreateWhereClause`, `Removable`, `SyntaxMapping`, and `SyntaxMappingBuilder`.

## Risks
Many invariants are debug assertions. Overlapping edits are rejected during application. Local whitespace heuristics do not replace formatting.

## Test/build signals
In-file tests cover basic usage, annotations, independent/dependent insertions, and mapping-sensitive replacement behavior.
