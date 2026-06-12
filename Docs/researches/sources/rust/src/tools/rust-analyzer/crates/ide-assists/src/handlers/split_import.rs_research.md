# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/split_import.rs

## Purpose
This handler wraps the tail of a path import into a nested use tree. It turns `use std::collections::HashMap;` at the selected `::` into `use std::{collections::HashMap};`.

## Important APIs/Data Structures
The entry point is `split_import(acc, ctx)`. It works with the selected `T![::]` token, `ast::Path`, `ast::UseTree`, and `UseTree::split_prefix_with_editor`.

## Control Flow
The assist finds a double-colon token at the cursor, casts its parent to a path, and takes the qualifier as the prefix to split. It locates the enclosing `UseTree` from the top path. Before offering the edit, it rejects malformed use trees containing `ERROR` nodes and rejects use trees without a final path segment. The edit creates an editor for the use tree and delegates the structural transformation to `split_prefix_with_editor`.

## Dependencies
The handler depends entirely on syntax AST editing and the built-in `UseTree` edit helper. It does not use semantic resolution.

## Integration Points
The assist registers as `split_import` and applies to the current file. It complements import manipulation assists such as `unmerge_imports` by operating on nested use-tree structure rather than adding or removing import items.

## Risks
Because it is token-position driven, malformed imports and incomplete `use std::` syntax must be rejected to avoid creating invalid trees. Correctness depends on `split_prefix_with_editor` preserving aliases, nested lists, and punctuation around the selected prefix.

## Test/Build Signals
Tests cover simple imports, existing import trees, assist target range, a malformed triple-colon regression, and incomplete empty-use syntax.
