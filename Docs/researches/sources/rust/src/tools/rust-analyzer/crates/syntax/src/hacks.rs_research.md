# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/hacks.rs

## Purpose
This file contains intentionally discouraged practical helpers. Its only current function parses an expression from a string by embedding it into a larger Rust source snippet. The module header asks contributors to avoid adding new usages.

## Important APIs/Data Structures
- `parse_expr_from_str(s: &str, edition: Edition) -> Option<ast::Expr>`: trims input, parses it as the contents of a parenthesized constant initializer, then extracts the inner expression.

## Control Flow
The function:
1. Trims the input string.
2. Builds `const _: () = ({s}\n);`, including a newline so line comments in `s` do not consume the closing syntax.
3. Parses the synthetic source file under the requested edition.
4. Finds the first `ast::ParenExpr` descendant.
5. Returns its inner expression without checking exact text equality, because whitespace and comments may differ.

## Dependencies
- Depends on `parser::Edition`.
- Uses crate `AstNode` and generated `ast` types.
- Relies on `ast::SourceFile::parse` and descendant traversal.

## Integration Points
- Provides a fallback bridge for callers that only have expression text and need an `ast::Expr`.
- Similar in spirit to private `ast_from_text` helpers in `make.rs`, but exposed from a module explicitly labeled as hacks.

## Risks
- String embedding can parse inputs differently from their original context.
- The function returns the first parenthesized expression descendant, assuming the synthetic wrapper remains the first relevant `ParenExpr`.
- It does not verify text equivalence or parse errors.
- It encourages stringly typed AST construction, which the surrounding AST construction code is trying to reduce.

## Test/Build Signals
- Tests should include line comments, leading/trailing whitespace, edition-sensitive syntax, parse failures, and expressions containing nested parentheses.
- Build failures after parser/API changes are likely because the function depends on synthetic-source parsing and generated AST casts.
