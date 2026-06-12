# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/prec.rs

## Purpose
This file models Rust expression precedence and parenthesization requirements for syntax editing. It allows callers to ask what precedence an expression has and whether replacing or embedding an expression requires parentheses to preserve parsing.

The implementation cites the Rust Reference, Pratt parsing, and rustc parser utilities as conceptual sources in comments.

## Important APIs/Data Structures
- `ExprPrecedence`: ordered precedence categories from `Jump` through `Unambiguous`.
- `ExprPrecedence::needs_parentheses_in`: coarse precedence comparison for nested contexts.
- `Fixity`: left, right, or non-associative operator classification.
- `precedence(&ast::Expr)`: maps generated expression variants and operator kinds to `ExprPrecedence`.
- `Expr::precedence`, `needs_parens_in`, and `needs_parens_in_place_of`.
- Internal helpers: `check_ancestry`, `next_token_of`, `needs_parens_in_expr`, `needs_parens_in_stmt`, `binding_power`, prefix/postfix/paren-like checks, `requires_semi_to_be_stmt`, trailing-brace checks, and child-order checks.

## Control Flow
The main flow is:
1. Classify an expression by variant and operator kind.
2. For parenthesization, first verify the replacement node is under the claimed parent.
3. Dispatch by parent kind: expression, statement, statement list, argument list, or match arm.
4. Apply special cases before generic binding-power comparison.

Special cases include function-pointer field calls, block-following syntax such as `if return {}`, return-like expressions before `||`/`&&`, casts followed by `<`/`<<`, let-else constraints, statement parsing around braces, and postfix/prefix associativity.

## Dependencies
- Uses `stdx::always` for invariant diagnostics.
- Depends on `AstNode`, `SyntaxNode`, `Direction`, `T`, `skip_trivia_token`, generated `ast` types, operator enums, `HasArgList`, `RangeItem`, and `match_ast`.

## Integration Points
- Used by syntax editing and AST construction code that removes or inserts parentheses.
- Interacts with generated expression APIs such as `BinExpr::op_kind`, `RangeExpr`, `CallExpr`, and statement/list parents.
- Depends on operator enums from `operators.rs` and expression helpers from generated/extension AST modules.
- Important for assists/refactorings that replace expressions while preserving Rust parse semantics.

## Risks
- Parenthesization is highly context-sensitive; missing a special case can produce syntactically valid but semantically different edits.
- The binding-power table must stay aligned with Rust grammar and parser behavior.
- Parser recovery shapes influence statement and block-edge behavior.
- `check_ancestry` returns false after an invariant diagnostic if text ranges/ancestors disagree, which may mask caller misuse by declining to parenthesize.
- New expression kinds or operators require updates in `precedence` and `binding_power`.

## Test/Build Signals
- Exhaustive match failures indicate new expression variants need classification.
- Assist/refactor tests that remove, add, or replace expressions are the strongest behavioral signal.
- Targeted tests should include nested binary operators, casts before comparisons, closures, let-else, block expressions, field calls, range expressions, and return/break/yield edge cases.
- Formatting or parse-diff tests can catch missing parentheses after generated edits.
