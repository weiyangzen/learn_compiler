# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/lib.rs

## Purpose
Public facade for the rust-analyzer syntax crate. It documents the CST/AST split, declares core modules, re-exports the public syntax API, and defines the generic `Parse<T>` result used by source-file and expression parsing.

## Important APIs/data structures
`Parse<T>` stores an optional green tree, optional shared parse errors, and a phantom AST type. Main APIs are `syntax_node`, `errors`, `tree`, `ok`, `to_syntax`, `cast`, `debug_dump`, and `Parse<SourceFile>::reparse`. Public re-exports include `SyntaxNode`, `SyntaxToken`, `SyntaxKind`, `TextRange`, `AstNode`, `AstToken`, `SyntaxError`, `TokenText`, `Edition`, and rowan traversal types.

## Control flow
Callers parse into `Parse<T>`, access the root as raw syntax or typed AST, and collect errors through `Parse::errors`, which appends validation diagnostics. `SourceFile::reparse` tries incremental reparsing first and falls back to full text replacement plus parse. `ast::Expr::parse` dispatches to `TopEntryPoint::Expr` and asserts the root is expression-like or `ERROR`.

## Dependencies
Local modules include `parsing`, `ptr`, `syntax_error`, `syntax_node`, `token_text`, `validation`, `ast`, `syntax_editor`, `ted`, and `utils`. External crates include `parser`, `rowan`, `triomphe`, `stdx`, `smol_str`, and `rustc_literal_escaper`.

## Integration points
This file is the crate boundary used by downstream rust-analyzer crates. `Parse::errors` integrates parser, lexer, and validation diagnostics. `Parse<SourceFile>::reparse` integrates editor text edits with `parsing::incremental_reparse`.

## Risks
Typed `tree()` unwraps and can panic for incompatible roots. Incremental reparsing notes that validation errors are not handled in the incremental path itself. The custom `Drop` offloads green-tree destruction to a background thread, changing memory release timing.

## Test/build signals
Doctests cover expression parsing panic behavior. `src/tests.rs` exercises parsing, validation, fuzz cases, reparsing, benchmarking, and self-hosting through this facade.
