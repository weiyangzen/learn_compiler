# Research: sources/rustfmt/src/stmt.rs

## Purpose
This file wraps AST statements with last-statement context and implements statement rewriting.

## Important APIs/Data Structures
`Stmt<'a>` stores an `ast::Stmt` reference and an `is_last` flag. Constructors include `from_simple_block`, `from_ast_node`, and `from_ast_nodes`. `to_item`, `is_empty`, and `is_last_expr` expose statement classification.

## Control Flow
`from_ast_nodes` marks only the final statement as last. `Rewrite for Stmt` chooses `ExprType::SubExpression` for final expression statements in edition 2024+ unless the expression is `return`, `continue`, or `break`; otherwise it uses statement formatting. `format_stmt` handles `let`, expression, and semicolon statements, computes semicolon suffixes, formats expressions, and restores removed comments.

## Dependencies
It depends on expression formatting and simple-block detection, style edition, rewrite/shape traits, file-line range macros, span utilities, semicolon logic, and comment recovery.

## Integration Points
Block formatting wraps raw AST statements as `Stmt` values before rewriting. It feeds item extraction into reorder logic and preserves final-expression behavior in blocks.

## Risks
Final expression detection affects whether trailing semicolons are added and how expressions are shaped. Item, macro-call, and empty statements return `Unknown` here, so callers must route those elsewhere. File-line skipping returns rewrite errors.

## Test/Build Signals
No unit tests are local. Fixture signals include last expression blocks, explicit semicolons, return/break/continue tail expressions, simple block extraction, comments removed by expression formatting, and partial formatting ranges.
