# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/make.rs

## Purpose
This module provides free-standing constructors for building small Rust AST fragments from existing AST pieces. It is intentionally a "stupid constructor" layer: functions assemble finished syntax from immediate children and avoid semantic transformations, while more convenient shortcuts live in the nested `ext` module.

The file also documents an important design constraint: public APIs should prefer piecewise construction, and internal `parse(format!(...))` helpers are an implementation detail that should be replaced over time by the local `quote!` mechanism.

## Important APIs/Data Structures
- `ext` constructors: convenience helpers like `ident_path`, `path_from_idents`, `field_from_idents`, default expressions, primitive/default types, and `token_tree_from_node`.
- Name and token constructors: `name`, `name_ref`, `name_ref_self_ty`, `lifetime`, `token`, and `tokens::*`.
- Type constructors: `ty`, `ty_placeholder`, `ty_unit`, `ty_tuple`, `ty_ref`, `ty_path`, `ty_alias`, `ty_fn_ptr`, `impl_trait_type`, `type_bound*`, generic parameter/argument builders, and visibility helpers.
- Item/module constructors: `item_list`, `mod_`, `assoc_item_list`, `impl_`, `impl_trait`, `trait_`, `fn_`, `struct_`, `enum_`, `item_const`, and `item_static`.
- Path/use constructors: `path_segment*`, `path_unqualified`, `path_qualified`, `path_concat`, `path_from_segments`, `join_paths`, `use_tree*`, and `use_`.
- Expression/pattern/statement constructors: `block_expr`, `expr_*`, `arg_list`, `ident_pat`, `tuple_pat`, `record_pat*`, `match_arm*`, `let_stmt`, `let_else_stmt`, and `expr_stmt`.
- Attribute/meta/token-tree constructors: `attr_outer`, `attr_inner`, `meta_*`, `cfg_attr_meta`, `cfg_flag`, and `token_tree`.
- Private helpers: `ast_from_text`, `ast_from_text_with_edition`, `raw_ident_esc`, `merge_gen_params`, `merge_where_clause`, `expr_from_text`, and `block_whitespace`.

## Control Flow
Most constructors follow one of two paths:
1. Use `quote!` to directly assemble a rowan green tree with typed nodes and tokens.
2. Build a small Rust source snippet with `format!`, parse it via `SourceFile::parse`, and extract the requested AST node with `ast_from_text`.

`ast_from_text` parses under a chosen edition, casts the first descendant of the requested AST type, detaches/clones it for reuse, and asserts that the resulting node starts at offset zero. Token helpers use a cached `SOURCE_FILE` parse or small parse snippets to retrieve reusable tokens.

Some constructors merge input lists before rendering. For example, `impl_trait` merges trait/type generics and where clauses, while tuple and argument constructors handle comma placement.

## Dependencies
- Imports `parser::Edition` and token macro `T`.
- Uses `either`, `itertools`, `rowan::NodeOrToken`, and `stdx` formatting/assertion helpers.
- Depends on crate-level AST types, `AstNode`, `SourceFile`, `SyntaxKind`, `SyntaxToken`, and `utils::is_raw_identifier`.
- Depends on the sibling `make::quote` macro module for structured construction.

## Integration Points
- This is the base constructor layer for assists, refactorings, syntax editing, and `SyntaxFactory`.
- `syntax_factory/constructors.rs` wraps these constructors to clone nodes for update and optionally build syntax mappings.
- `token_ext.rs` test helpers call `make::tokens::literal` and related token constructors.
- `node_ext.rs` relies on AST shapes produced here remaining compatible with generated AST accessors.

## Risks
- Many constructors still use string formatting and parsing, so malformed rendering can silently pick a different AST shape or panic during `unwrap`.
- Public `path_from_text` and `path_from_text_with_edition` are marked as FIXME and expose stringly typed construction.
- Manual whitespace and indentation logic in list/block constructors can affect formatting-sensitive downstream replacements.
- `hacky_block_expr` explicitly preserves comments/whitespace through manual string assembly and is fragile.
- Constructors often unwrap expected children after parsing; grammar changes can turn these into panics.
- `raw_ident_esc` depends on current edition keyword rules.

## Test/Build Signals
- The local `#[cfg(test)]` module checks selected constructor shapes with `expect_test`.
- Syntax crate tests and rust-analyzer assist/refactor tests are important integration signals because this module feeds generated edits.
- Build errors after grammar changes usually indicate constructor signatures or cast targets no longer match generated AST.
- Useful targeted checks include constructor tests for generics, where clauses, token trees, patterns, and literal/token helper behavior.
