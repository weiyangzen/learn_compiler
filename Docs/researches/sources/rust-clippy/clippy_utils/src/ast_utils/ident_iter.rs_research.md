# Research: sources/rust-clippy/clippy_utils/src/ast_utils/ident_iter.rs

## Purpose

`ident_iter.rs` provides `IdentIter`, a small iterator that collects and yields all `rustc_span::symbol::Ident` values found inside a Rust AST expression or attribute.

## Important APIs/Data Structures

- `IdentIter(std::vec::IntoIter<Ident>)` implements `Iterator<Item = Ident>` and `FusedIterator`.
- `From<&Expr>` builds an iterator by walking an AST expression.
- `From<&Attribute>` builds an iterator by walking an AST attribute.
- `IdentCollector(Vec<Ident>)` implements `rustc_ast::visit::Visitor`.

## Control Flow

Conversion creates a default collector, walks the input AST node with rustc's visitor helpers, and converts the collected vector into an owned iterator. `visit_ident` pushes each ident encountered by the traversal.

## Dependencies

The file depends on `rustc_ast::visit::{Visitor, walk_attribute, walk_expr}`, `rustc_ast::{Attribute, Expr}`, `Ident`, and `core::iter::FusedIterator`.

## Integration Points

It is re-exported by `ast_utils/mod.rs` for lints or helpers that need to scan AST syntax for identifiers without writing a custom visitor.

## Risks

The iterator eagerly allocates a vector rather than streaming. It only sees identifiers reached by rustc's AST visitor implementation, so traversal behavior changes in rustc can affect results.

## Test/Build Signals

Useful tests would convert expressions and attributes containing nested paths, macros, and attribute arguments, then assert the identifier sequence. Build success confirms visitor trait signatures are current.
