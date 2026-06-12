# Research: sources/rust/src/tools/clippy/clippy_utils/src/ast_utils/ident_iter.rs

## Purpose
This utility provides an iterator over all identifiers found inside a rustc AST expression or attribute.

## Important APIs/Data Structures
`IdentIter` wraps `std::vec::IntoIter<Ident>` and implements `Iterator<Item = Ident>` plus `FusedIterator`. `IdentCollector` is a private visitor that accumulates identifiers in a `Vec<Ident>`.

## Control Flow
`From<&Expr>` creates a default collector, walks the expression with `walk_expr`, and returns an iterator over collected identifiers. `From<&Attribute>` does the same through `walk_attribute`. The visitor's `visit_ident` hook pushes every encountered identifier.

## Dependencies
The file depends on `rustc_ast::visit::{Visitor, walk_attribute, walk_expr}`, `rustc_ast::{Attribute, Expr}`, and `rustc_span::symbol::Ident`.

## Integration Points
`ast_utils/mod.rs` publicly re-exports `IdentIter`, making it available to other Clippy utility users that need simple identifier traversal without writing a visitor.

## Risks
The iterator eagerly collects into a vector, so it is simple but not streaming. It follows rustc AST visitor semantics, so newly added AST forms require rustc's walker to visit identifiers correctly.

## Test/Build Signals
Compilation verifies visitor trait compatibility. Unit or UI tests that depend on identifier extraction should cover expressions and attributes with nested identifiers.
