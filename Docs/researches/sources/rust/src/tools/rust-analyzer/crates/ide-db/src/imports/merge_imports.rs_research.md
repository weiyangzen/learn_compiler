# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/imports/merge_imports.rs

## Purpose
This file implements syntax-level merging, normalization, and ordering of Rust `use` trees. It preserves semantics while combining compatible imports according to crate, module, or one-style merge behavior.

## Important APIs/data structures
`MergeBehavior` defines allowed merge breadth: `Crate`, `Module`, or `One`. `NormalizationStyle` controls whether redundant tree-list braces collapse normally or the root remains one-style wrapped. Public APIs include `try_merge_imports`, `try_merge_trees`, `try_normalize_import`, `common_prefix`, `eq_visibility`, and `eq_attrs`. Internal ordering uses `use_tree_cmp`, `use_tree_cmp_bin_search`, `path_segment_cmp`, and a rustfmt-derived `version_sort` module.

## Control flow
`try_merge_imports` first rejects imports with unequal visibility or attributes, clones both use items for mutation, merges their use trees, then normalizes. `try_merge_trees_mut` handles one-style wrapping or computes a shared path prefix and splits both trees before recursive merging. `recursive_merge` sorts existing subtrees for binary search, merges matching prefixes recursively, handles `self`/glob/alias special cases, and appends unmatched trees. Normalization recursively flattens single-child lists, unnests one-style lists, merges compatible sibling trees, and sorts final subtrees.

## Dependencies
The module uses syntax AST editing-in-place APIs (`ted`, `Removable`, `make`), parser tokens, `itertools`, rust-analyzer syntax helpers for visibility equality, and rustfmt-compatible version ordering logic.

## Integration points
`insert_use.rs` calls this module when adding imports. Formatting-sensitive IDE features rely on its ordering to approximate rustfmt import ordering and avoid duplicate or redundant imports.

## Risks
Use-tree semantics around `self`, glob imports, aliases, and nested braces are easy to break. Module-style merging intentionally rejects some nested cases. Attribute equality is text-based after sorting, which treats reordered attributes as equal but does not semantically normalize attribute expressions.

## Test/build signals
The direct tests are in `insert_use/tests.rs`, especially merge groups, globs, cfg-gated merges, module-style failure cases, one-style normalization, alias replacement from `as _`, and rustfmt-like ordering scenarios.
