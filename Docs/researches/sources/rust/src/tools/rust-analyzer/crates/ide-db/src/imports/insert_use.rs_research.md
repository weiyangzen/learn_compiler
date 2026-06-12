# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/imports/insert_use.rs

## Purpose
This file handles the syntactic insertion of `use` items into a selected file, module, or block scope. It chooses an insertion container, decides whether to merge with existing imports, preserves cfg requirements, groups imports, and places new imports around comments, inner attributes, shebangs, and braces.

## Important APIs/data structures
`ImportGranularity` defines crate/module/item/one-style grouping. `InsertUseConfig` controls granularity enforcement, prefix kind, grouping, and glob-merge skipping. `ImportScope` records the target scope plus required cfg attributes. `ImportScopeKind` distinguishes source files, module item lists, and block statement lists. Public entry points are `insert_use_with_editor`, `insert_uses_with_editor`, `insert_use_as_alias_with_editor`, and `remove_use_tree_if_simple`.

## Control flow
`ImportScope::find_insert_use_container` walks semantic ancestors, handling macro-origin nodes and cfg-gated ancestors. It inserts locally into a block when a cfg chain cannot be merged into an existing matching cfg import. Insert logic maps configured granularity to `MergeBehavior`, optionally overrides it by `guess_granularity_from_scope`, constructs a new `ast::Use`, and tries to merge into existing imports via `try_merge_imports`. If merging fails, `insert_use_with_editor_` orders the new item by import group (`std`/external/crate/self/super/one), sorted position inside a group, or header-aware first insertion.

## Dependencies
The module depends on HIR `Semantics` and `PrefixKind`, syntax AST editing APIs, `SyntaxEditor`, indentation helpers, and local merge helpers (`try_merge_imports`, `use_tree_cmp`, visibility/attribute equality).

## Integration points
Import assists, completion resolve, auto-import, and diagnostics can pass a computed import path into this module to create concrete edits. The module expects callers to supply an appropriate `SyntaxEditor` rooted at the insertion scope.

## Risks
Cfg propagation and macro-origin scopes are subtle; a wrong scope can change conditional compilation behavior. Granularity guessing is heuristic and can misinterpret mixed-style imports. Header/comment insertion is syntax-only, so unusual comments may be classified as license/module headers incorrectly.

## Test/build signals
The sibling `insert_use/tests.rs` file directly exercises insertion order, grouping, merging, cfg behavior, globs, aliases, empty files/modules, inner attributes, shebangs, and regression scenarios.
