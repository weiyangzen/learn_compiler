# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/src/fragments.rs

## Purpose
This file parses arbitrary SSR snippets as specific Rust syntax fragments. SSR patterns can represent expressions, types, items, patterns, or statements, and this module determines which fragment parses cleanly by embedding the snippet in a surrounding Rust template.

## Important APIs/data structures
The public crate-internal functions are `ty`, `item`, `pat`, `expr`, and `stmt`, each returning a `SyntaxNode` on success. The generic helper `fragment<T: AstNode>` inserts the snippet into a template, parses a `SourceFile`, finds the desired AST node type, verifies the node text exactly equals the trimmed snippet, and clones the subtree.

## Control flow
`parsing.rs` calls these functions when building parsed SSR rules. Most fragment kinds use the shared `fragment` helper. `stmt` has custom handling: it embeds the snippet in a block, extracts an `ast::Stmt`, and detaches a parser-inserted trailing semicolon when the original snippet did not end in one.

## Dependencies
The module depends on `syntax::SourceFile`, `syntax::Edition::CURRENT`, `AstNode`, `SyntaxNode`, and AST fragment types (`ast::Type`, `ast::Item`, `ast::Pat`, `ast::Expr`, `ast::Stmt`).

## Integration points
Fragment parsing is the bridge from textual SSR patterns with placeholder stand-ins to syntax trees used by resolving, matching, and replacement rendering. It directly affects which rules are generated for ambiguous inputs such as a single path that can parse as expression, type, item, pattern, or statement.

## Risks
The approach is intentionally heuristic: snippets are valid only if they fit one of the hard-coded wrapper templates and round-trip textually. Rust grammar changes or parser recovery behavior can change which fragments are accepted. Statement semicolon normalization is subtle and can reject valid-looking snippets if text comparison no longer matches parser output.

## Test/build signals
Coverage comes through SSR parser and transformation tests, especially tests for statement matching/replacement, path ambiguity, item/type/pattern replacement, and invalid pattern/template errors. Build failures would appear if syntax AST APIs or edition constants change.
