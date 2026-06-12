# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/items/use_item.rs

## Purpose
This file parses `use` items and nested use trees, including glob imports, absolute imports, grouped imports, aliases, and recovery inside use tree lists.

## Important APIs and data structures
- `use_` parses a full `use ...;` item.
- `use_tree` parses one tree and returns whether it consumed a valid tree.
- `use_tree_list` parses `{ ... }` groups.
- `USE_TREE_LIST_RECOVERY_SET` and `USE_TREE_LIST_FIRST_SET` guide recovery inside grouped imports.

## Control flow
`use_` consumes `use`, parses a top-level use tree, expects a semicolon, and completes `USE`. `use_tree` dispatches on `*`, `::*`, nested braces, `::{...}`, or a use path. After a path it accepts `as` aliases or `::*`/`::{...}` tails. Invalid top-level trees recover to item context; invalid nested trees bump one token to keep braces balanced. Lists use shared `delimited`.

## Dependencies
The module depends on path parsing, rename helper `opt_rename`, shared `delimited`, and item recovery sets from the parent module.

## Integration points
`items.rs` dispatches `use` items here and re-exports `use_tree_list` for reparsing. Path parsing has a special use mode that stops before `::*` or `::{...}` tails so this file can own those constructs.

## Risks
Absolute paths and nested groups require lookahead around `::`. Recovery must avoid consuming following items after malformed imports. `USE_TREE_LIST_FIRST_SET` is intentionally small, so changes to valid use-tree starters must update it and path handling together.

## Test/build signals
Inline tests cover plain imports, globs, absolute globs, aliases, path groups, and recovery. Use-item parser fixtures and reparser tests for `USE_TREE_LIST` validate behavior.
