# Research: sources/rust/src/tools/clippy/clippy_lints/src/unnecessary_self_imports.rs

## Purpose
This early lint detects imports ending in `::{self}` that can usually be written more simply by omitting the nested self segment.

## Important APIs/Data Structures
The pass is `UnnecessarySelfImports`. Its logic is in `check_item`, which inspects AST `ItemKind::Use` and `UseTreeKind::Nested`.

## Control Flow
The lint matches a use tree with exactly one nested item, where that nested item's prefix is `self`. It then suggests replacing the suffix from the last outer segment through the item semicolon with the last segment plus any alias.

## Dependencies
It depends on rustc AST use-tree structures, early lint context, keyword symbol `self`, and diagnostic suggestions.

## Integration Points
This is an `EarlyLintPass`, so it runs before HIR/type resolution. It is a restriction lint because semantic changes are possible.

## Risks
Removing `::{self}` can import non-module items at the same path and create naming conflicts. The lint explicitly notes this and marks applicability as maybe incorrect.

## Test/Build Signals
Tests should cover simple `use path::{self};`, aliases, multi-item nested imports skipped, glob imports skipped, and semantic-risk messaging. Build risk is tied to AST use-tree shape changes.
