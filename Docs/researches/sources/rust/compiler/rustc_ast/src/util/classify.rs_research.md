# Research: sources/rust/compiler/rustc_ast/src/util/classify.rs

## Purpose
This file classifies AST expressions for parser and pretty-printer decisions, especially where parsing must decide whether an expression is complete or whether following punctuation starts a new construct. It also identifies leading labels and trailing braces that require special diagnostics or parenthesization.

## Important APIs/Data Structures
- `expr_is_complete` identifies expression kinds that naturally terminate syntactic positions, such as `if`, `match`, blocks, loops, try blocks, and const blocks.
- `expr_requires_semi_to_be_stmt` answers whether an expression needs a semicolon to be treated as a statement, with a braced macro-call special case.
- `leading_labeled_expr` follows the left edge through wrapper expressions to detect labeled loop/block expressions.
- `TrailingBrace` distinguishes a trailing brace from a braced macro call versus another expression.
- `expr_trailing_brace` finds the innermost expression that syntactically ends in `}`.
- `type_trailing_braced_mac_call` searches type syntax for trailing braced macro calls.

## Control Flow
The classification functions use exhaustive `ExprKind` and `TyKind` matching. `leading_labeled_expr` repeatedly walks through left-associative or receiver-like wrappers until it reaches a potentially labeled expression or a terminating expression kind. `expr_trailing_brace` similarly follows the rightmost expression path until it finds a braced construct, a braced macro call, or a construct that cannot end in a brace.

## Dependencies
The module depends on `crate::ast` expression/type structures, `MatchKind`, and `crate::token::Delimiter` for macro delimiter checks.

## Integration Points
The parser uses these classifications when parsing statements and match arms to avoid consuming tokens that should start a new arm or statement. Diagnostic code uses trailing-brace classification to suggest changing macro delimiters or adding parentheses. Pretty-printing uses similar expression boundary information to decide when parentheses or semicolons are needed.

## Risks
This file must stay synchronized with new `ExprKind` and `TyKind` variants. Missing a wrapper in the recursive paths can produce wrong parse recovery or diagnostics. Overclassifying expressions as complete can prematurely terminate parsing; underclassifying them can cause the parser to consume tokens into the wrong expression.

## Test/Build Signals
No direct unit tests are present. Parser UI tests for match arms, expression statements, labeled breaks, struct literals, braced macro calls, and diagnostic suggestions are the meaningful signal.
