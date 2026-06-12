# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast.rs

## Purpose
This file is the central AST facade over untyped `SyntaxNode`s and `SyntaxToken`s. It declares the typed AST traits, re-exports generated and extension APIs, and contains focused tests for doc comments and where predicates.

## Important APIs/Data Structures
`AstNode` defines typed node casting, kind checks, syntax access, and clone helpers for updates or detached subtrees. `AstToken` provides the token equivalent. `AstChildren<N>` iterates syntax-node children cast to a requested AST type. `RangeItem` abstracts shared range expression/pattern behavior.

The file re-exports node, token, operator, extension, and trait APIs from submodules such as `generated`, `node_ext`, `operators`, `token_ext`, and `traits`. It also implements `AstNode` and `HasAttrs` for `Either<L, R>`.

## Control Flow
Typed casting flows through `can_cast` and `cast`, while typed child lookup is delegated to the private `support` helpers. `AstChildren::next` scans underlying syntax children until a cast succeeds. The inline tests parse fixtures and traverse descendants to verify doc-comment extraction and where-clause structure.

## Dependencies
The file depends on `either::Either`, `std::marker::PhantomData`, syntax node/token types, `SyntaxKind`, and parser editions in tests.

## Integration Points
This is the main import surface for code that works with rust-analyzer AST types. Other listed files, including expression extensions and editing helpers, build on these traits and re-exports.

## Risks
`AstNode::kind()` defaults to panic for dynamic syntax kinds, so callers must only use it where statically supported. Typed wrappers assume zero-cost representation over syntax nodes; changing wrapper representation would affect many APIs. The `Either` impl casts left first, which matters if two sides could accept the same kind.

## Test/Build Signals
Inline tests cover doc-comment filtering and preservation, block comment suffix stripping, four-slash comments, and where-predicate parsing. Crate compilation also validates that generated AST modules and re-exports remain coherent.
