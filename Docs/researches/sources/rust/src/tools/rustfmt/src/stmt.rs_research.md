# Research: sources/rust/src/tools/rustfmt/src/stmt.rs

## Purpose
This file wraps AST statements with last-statement context and implements statement rewriting.

## Important APIs/data structures
`Stmt<'a>` stores an `ast::Stmt` reference and an `is_last` flag. Constructors include `from_simple_block`, `from_ast_node`, and `from_ast_nodes`. `format_stmt` performs the actual statement formatting.

## Control flow
`from_ast_nodes` marks only the final statement in an iterator as last. `rewrite_result` chooses `ExprType::SubExpression` for Edition 2024 last expression statements when applicable, otherwise `ExprType::Statement`. `format_stmt` skips out-of-range spans, formats locals or expressions, appends a semicolon when `semicolon_for_stmt` says so, and recovers removed comments.

## Dependencies
It depends on expression formatting, simple-block detection, comment recovery, `Shape`, `Rewrite`, `Spanned`, file-line filtering, and semicolon utilities.

## Integration points
Block formatting converts rustc statements into `Stmt` wrappers so expression formatting can account for last-expression semantics and semicolon behavior.

## Risks
Last expression detection excludes `return`, `continue`, and `break`. Edition-specific subexpression handling can affect block formatting. Unsupported item, macro call, and empty statements return `Unknown` for other visitors to handle.

## Test/build signals
Tests should cover final block expressions, semicolon insertion/removal, simple block flattening, comments around statements, loop blocks, and Edition 2024 statement behavior.
