# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ptr.rs

## Purpose
Provides lightweight pointers to syntax and AST nodes by storing location/kind instead of retaining whole syntax trees.

## Important APIs/data structures
`SyntaxNodePtr` is rowan's pointer specialized to `RustLanguage`. `AstPtr<N>` wraps it with an AST type and supports `new`, `to_node`, `syntax_node_ptr`, `text_range`, `cast`, `kind`, `upcast`, `try_from_raw`, `wrap_left`, and `wrap_right`.

## Control flow
Callers create pointers from current AST nodes, store/copy/hash them cheaply, then resolve with `to_node(root)` when a syntax tree is available. Cast methods change the typed wrapper only when the raw kind is compatible.

## Dependencies
Depends on rowan pointer support, `AstNode`, `SyntaxNode`, `RustLanguage`, and `TextRange`.

## Integration points
Used by syntax consumers that must avoid keeping full trees resident. `syntax_editor/edit_algo.rs` uses `SyntaxNodePtr` to map immutable nodes into a mutable clone.

## Risks
`to_node` unwraps the typed cast, so stale pointers, wrong roots, or incompatible kinds can panic. Pointers are tied to a tree shape, not stable semantic identity.

## Test/build signals
`test_local_syntax_ptr` parses a struct, points at a record field, resolves from the root, and asserts equality.
