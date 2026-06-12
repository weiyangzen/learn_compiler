# Research: sources/rust/compiler/rustc_ast/src/util/parser.rs

## Purpose
This file defines parser-facing operator classification, precedence, associativity, and a helper for detecting unparenthesized struct literals inside expressions. It centralizes decisions used by expression parsing and pretty-printing.

## Important APIs/Data Structures
- `AssocOp` maps tokens to assignment, binary, cast, and range operators.
- `Fixity` records left, right, or non-associative operator behavior.
- `AssocOp::{from_token, precedence, fixity, is_comparison, is_assign_like, can_continue_expr_unambiguously}` provide parser decision helpers.
- `ExprPrecedence` orders expression forms from jumps through unambiguous postfix/path forms.
- `prec_let_scrutinee_needs_par` and `needs_par_as_let_scrutinee` encode let-scrutinee parenthesization thresholds.
- `contains_exterior_struct_lit` detects struct literals not protected by delimiters.

## Control Flow
`AssocOp::from_token` pattern-matches token kinds and the `as` keyword into semantic operators. Precedence and fixity then delegate to AST binary operator methods or hard-code assignment, cast, and range behavior. `contains_exterior_struct_lit` recursively traverses only expression forms that preserve an exterior struct literal position, stopping at delimiters and unrelated expression forms.

## Dependencies
The module depends on AST expression and operator types from `crate::ast`, token definitions from `crate::token`, and keyword symbols from `rustc_span::kw`.

## Integration Points
The expression parser uses these mappings for precedence climbing and recovery. Pretty-printers use precedence and let-scrutinee helpers to decide when parentheses are required. Diagnostics use `can_continue_expr_unambiguously` and `contains_exterior_struct_lit` to produce safer suggestions.

## Risks
Operator precedence and fixity are grammar-defining. Adding or changing tokens without updating this file can misparse expressions. `contains_exterior_struct_lit` must track new expression wrappers that expose their receiver/operand without delimiters, or parser recovery around struct literals can regress.

## Test/Build Signals
No local unit tests are present. Parser UI tests for operator precedence, assignment associativity, cast/range parsing, let chains, and struct literal ambiguity are the relevant build signals.
