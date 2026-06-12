# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/generated.rs

## Purpose
This file is a hand-written wrapper around generated AST submodules. It exposes generated nodes internally and supplies the special `Stmt` AST implementation.

## Important APIs/Data Structures
The file declares `pub(crate) mod nodes` and `pub(crate) mod tokens` with rustfmt skipped, imports `AstNode`, `SyntaxKind`, and `SyntaxNode`, and re-exports `nodes::*` for internal use. The hand-written data structure handled here is the nested `Stmt` enum, whose variants include `LetStmt`, `ExprStmt`, and `Item`.

## Control Flow
`Stmt::can_cast` accepts `LET_STMT`, `EXPR_STMT`, or any kind accepted by `Item::can_cast`. `Stmt::cast` matches the syntax kind and constructs the corresponding variant, delegating item forms to `Item::cast`. `Stmt::syntax` returns the underlying syntax node for each variant.

## Dependencies
The file depends on generated sibling modules `nodes` and `tokens` by declaration, the syntax crate's `AstNode` trait, `SyntaxKind` constants, and `SyntaxNode`.

## Integration Points
This wrapper is part of the AST facade re-exported by `ast.rs`. Its `Stmt` implementation lets statement lists treat declarations/items, let statements, and expression statements through a single typed AST node.

## Risks
The listed source file does not contain the generated node and token bodies, so this report only covers the wrapper. The special `Stmt` implementation must remain synchronized with parser statement syntax and with the generated `Item`, `LetStmt`, and `ExprStmt` wrappers.

## Test/Build Signals
There are no inline tests here. Build success confirms that generated `nodes` and `tokens` modules contain the expected types and that `Stmt` variants match those definitions.
