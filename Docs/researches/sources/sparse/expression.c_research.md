# Research: sources/sparse/expression.c

## Purpose
`expression.c` parses C expressions from token streams into sparse AST `struct expression` nodes. It handles primary expressions, literals, builtins, casts, postfix/unary operators, precedence climbing for binary/logical/comma operators, conditionals, assignments, generic selections, and statement expressions.

## Important APIs/Data Structures
- Public parsers are `parse_expression()`, `conditional_expression()`, `assignment_expression()`, `primary_expression()`, `parens_expression()`, and `string_expression()`.
- `ALLOCATOR(type_expression, "type-expr-maps")` supports `_Generic` association lists.
- AST node types come from `expression.h`: `EXPR_VALUE`, `EXPR_FVALUE`, `EXPR_STRING`, `EXPR_SYMBOL`, `EXPR_BINOP`, `EXPR_COMPARE`, `EXPR_LOGICAL`, `EXPR_ASSIGNMENT`, `EXPR_CALL`, `EXPR_CONDITIONAL`, `EXPR_GENERIC`, and others.
- Numeric parsing uses target widths (`bits_in_int`, `bits_in_long`, `bits_in_longlong`) and assigns integer/float ctype and constexpr flags.

## Control Flow
Parsing starts at `parse_expression()`, which calls `comma_expression()`, then descends through assignment, conditional, logical, bitwise, equality, relational, shift, additive, multiplicative, cast, unary, postfix, and primary parsing. The `LR_BINOP_EXPRESSION` macro implements left-to-right parsing for precedence levels. Special primary paths parse `__builtin_types_compatible_p`, `__builtin_offsetof`, `_Generic`, enum constants, string literals, `__func__`, statement expressions, and bracketed type expressions.

## Dependencies
This file depends on tokens, symbols, scopes, parsing helpers, target type sizes, character/string literal helpers, and diagnostics via `lib.h`, `token.h`, `parse.h`, `symbol.h`, `scope.h`, `target.h`, and `char.h`.

## Integration Points
`parse.c` calls into these functions while building function bodies, initializers, and statement expressions. `evaluate.c` later annotates the AST with types and folds type-only constructs, while `expand.c` and `linearize.c` consume the resulting nodes. Builtin and reserved identifier handling ties parser behavior to identifiers declared elsewhere.

## Risks
- C grammar ambiguities around casts, compound literals, and parenthesized expressions are handled manually and are easy to regress.
- Numeric suffix and overflow handling depends on target bit widths and C90/C99 warning policy.
- `_Generic` parsing must correctly distinguish type associations from `default`.
- `__builtin_offsetof` builds nested `EXPR_OFFSETOF` chains; malformed member/index sequences can leave partial expressions.

## Test/Build Signals
Tests should cover numeric literal suffixes and overflow, statement expressions, casts with compound literals, postfix calls/member/array operations, `__func__`, `__builtin_types_compatible_p`, `__builtin_offsetof`, `_Generic`, assignment operators, and operator precedence. Build success requires the allocator declarations and token/symbol APIs to remain consistent.
