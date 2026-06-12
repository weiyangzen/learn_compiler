# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/make/quote.rs

## Purpose
This file implements a small `quote!`-like macro for constructing AST nodes directly as rowan green trees. It exists to reduce reliance on `parse(format!(...))` constructors in `make.rs` and to make AST construction more structured.

The macro is intentionally low-level: it builds the requested node shape but does not validate that the produced children match the ungrammar beyond casting the root node at the end.

## Important APIs/Data Structures
- `quote!`: root macro used as `quote! { Node { ... } }`, returning the corresponding `ast::Node`.
- `quote_impl!`: internal recursive macro that appends child nodes/tokens/whitespace/interpolations/repetitions.
- `ToNodeChild`: trait used for interpolation of AST nodes, `Option<T>`, and `()`.
- Re-exported rowan types: `GreenNode`, `GreenToken`, `NodeOrToken`, and `RSyntaxKind`.
- `verify_only_whitespaces`: const function that rejects non-whitespace string literals used as whitespace tokens.

Macro syntax supports AST node blocks, fixed tokens like `[::]`, custom token text like `[IDENT expr]`, whitespace literals, interpolation with `#var`, and simple separator-free repetitions.

## Control Flow
`quote!` creates a vector of green children, delegates recursive token-tree processing to `quote_impl!`, then wraps the single root green node in `SyntaxNode::new_root` and casts it to the requested AST type.

For nested node blocks, `quote_impl!` recursively creates an inner child vector, resolves the AST node kind through `AstNode::kind`, constructs a `GreenNode`, and appends it. For tokens, it uses either a `SyntaxKind` variant with supplied text or the `T!` token macro with static token text. Interpolation clones an existing AST subtree's green node into the output.

Repetition scans for exactly one pounded variable and iterates it with `IntoIterator`, appending the repeated template for each item.

## Dependencies
- Depends on rowan green-tree primitives.
- Depends on crate AST node types, `AstNode`, `SyntaxKind`, `SyntaxNode`, and token macro `T`.
- Used by `make.rs`; it is not a general public macro export.

## Integration Points
- `make.rs` uses `quote!` for constructors where direct node assembly is clearer or safer than parsing text.
- `SyntaxFactory` indirectly benefits through `make` wrappers.
- The generated AST API must provide `AstNode::kind` and `AstNode::cast` for macro root and nested node names.

## Risks
- The macro does not validate ungrammar child ordering or required children, so it can create syntactically invalid AST shapes that still cast to the root type.
- Repetition supports only one variable and no separator, so callers must encode commas/spacing manually.
- Interpolation clones subtrees; syntax mappings are not tracked here.
- Token text and token kind can be mismatched with `[KIND text]`.
- Whitespace literals are validated only as ASCII whitespace bytes through `is_ascii_whitespace`.

## Test/Build Signals
- Compile-time macro errors catch malformed macro invocations and unsupported repetitions.
- Runtime panics at root cast indicate that the generated root node does not match the requested AST type.
- Constructor tests in `make.rs` are the main practical validation of this macro's output shapes.
- Grammar changes that rename AST nodes or token kinds surface as compile errors in quote invocations.
