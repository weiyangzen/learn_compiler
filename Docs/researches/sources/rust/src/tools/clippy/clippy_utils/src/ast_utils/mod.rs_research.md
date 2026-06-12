# Research: sources/rust/src/tools/clippy/clippy_utils/src/ast_utils/mod.rs

## Purpose
This module provides structural equality and related helpers for `rustc_ast` nodes, intentionally ignoring spans and node IDs so lints can compare user-written syntax shapes.

## Important APIs/Data Structures
Important exports include `IdentIter`, `is_useless_with_eq_exprs`, `unordered_over`, and many `eq_*` functions for patterns, expressions, blocks, statements, items, types, generics, attributes, macro calls, and visibility. `is_cfg_test` detects direct `#[cfg(test)]`.

## Control Flow
Most functions are recursive pattern matches over AST enum variants. Parentheses are often normalized away, struct and pattern fields can be compared unordered, and helper combinators `both` and `over` handle optional and slice comparisons. Large match functions such as `eq_expr`, `eq_item_kind`, and `eq_ty` delegate to smaller `eq_*` functions.

## Dependencies
The module depends on `rustc_ast`, `rustc_span::sym`, local helpers `both` and `over`, and its sibling `ident_iter` module.

## Integration Points
Lint implementations can use this module when AST-level semantic equality is needed without source-location sensitivity. The public re-export of `IdentIter` makes identifier collection part of the module surface.

## Risks
Rust AST evolution can leave match arms incomplete or semantically stale. Some comparisons intentionally ignore details such as IDs and spans, so callers must not use these helpers for identity-sensitive decisions.

## Test/Build Signals
Compiler exhaustiveness errors are the first signal after AST enum changes. Focused tests should compare equivalent syntax with different spans/IDs and non-equivalent syntax that must remain distinct.
