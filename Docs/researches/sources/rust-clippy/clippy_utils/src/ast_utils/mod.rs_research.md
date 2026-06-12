# Research: sources/rust-clippy/clippy_utils/src/ast_utils/mod.rs

## Purpose

`ast_utils/mod.rs` contains utilities for working with `rustc_ast`, chiefly structural equality helpers that compare AST nodes while ignoring node ids and spans.

## Important APIs/Data Structures

- Public helpers include `is_useless_with_eq_exprs`, `unordered_over`, `eq_id`, `eq_pat`, `eq_field_pat`, `eq_maybe_qself`, `eq_path`, and `is_cfg_test`.
- The module re-exports `IdentIter`.
- Many private `eq_*` functions compare expressions, items, types, generics, attributes, macro calls, visibility, where predicates, and related AST structures.

## Control Flow

The equality helpers recursively pattern-match node kinds and compare semantic content. They normalize some wrappers such as parenthesized expressions, compare unordered structures where source order is not semantically relevant, and intentionally ignore spans, `NodeId`s, and some compiler-maintained fields.

## Dependencies

The module depends on `rustc_ast`, `rustc_span` identifiers and symbols, and local utility combinators `both` and `over`. It also depends on rustc AST enum layouts, making it sensitive to syntax model changes.

## Integration Points

Clippy lints use these helpers to identify duplicated or equivalent AST expressions before HIR lowering or when span-sensitive HIR comparison is not appropriate. `is_cfg_test` helps identify items directly annotated with `#[cfg(test)]`.

## Risks

Large recursive matches can lag behind rustc AST changes. Some comparisons intentionally treat forms as equal by kind rather than by every field, so callers must understand the semantic approximation. Unreachable or `todo!` branches can surface if new AST variants appear in unexpected contexts.

## Test/Build Signals

Tests should cover equality and inequality across expressions, patterns, types, generics, attributes, macro arguments, and order-insensitive struct fields or pattern alternatives. Compilation against rustc is an important signal because enum shape changes will break matches.
