# Research: sources/sparse/expand.c

## Purpose
`expand.c` performs semantic expansion and constant folding after parsing and type evaluation. It walks expressions, symbols, and statements to simplify constant integer/float operations, inline eligible calls, normalize initializer lists, compute expression costs, and expose side effects for later linearization/optimization.

## Important APIs/Data Structures
- Public APIs are `expand_symbol()`, `cast_value()`, `get_expression_value()`, `const_expression_value()`, `get_expression_value_silent()`, `expr_truth_value()`, and `is_zero_constant()`.
- Central data structures are `struct expression`, `struct statement`, `struct symbol`, expression lists, and initializer position nodes (`EXPR_POS`, `EXPR_INITIALIZER`).
- Cost constants come from `expand.h`: `SIDE_EFFECTS`, `UNSAFE`, `SELECT_COST`, and `BRANCH_COST`.
- A file-local `conservative` flag suppresses warnings and leaves unsafe folds unchanged for silent truth/zero checks.

## Control Flow
Expansion is dispatched by `expand_expression()`, which switches on `expr->type`. Arithmetic paths recurse into children, then call simplifiers such as `simplify_int_binop()`, `simplify_float_binop()`, `simplify_cmp_binop()`, `simplify_preop()`, and `expand_conditional()`. Statement expansion is handled by `expand_statement()`, which recursively covers declarations, returns, compound statements, if/loop/switch/case/goto, asm, context, and range statements. `expand_symbol()` expands a symbol initializer and, for functions, expands the body statement. Constant value helpers call `evaluate_expression()`, expand the tree, then validate `EXPR_VALUE` and integer-constant-expression flags as needed.

## Dependencies
This file depends on parser and semantic layers (`parse.h`, `symbol.h`, `expression.h`, `evaluate.h`, `target.h`) plus diagnostics and list helpers from `lib.h`. It calls `inline_function()` and `evaluate_statement()` for inline expansion, type comparison helpers such as `type_difference()`, and warning flags such as `Wcast_truncate`, `Woverride_init`, and `Wundef`.

## Integration Points
Expansion sits between AST evaluation and IR generation. `expression.c` produces the AST nodes expanded here, `evaluate.c` supplies types and flags used by folding, `inline.c` rewrites inline calls into statement expressions, and `linearize.c` later consumes the simplified expressions and statements. The value helpers are also used by parser/evaluator code needing compile-time constants.

## Risks
- Constant folding must preserve C signedness, width, taint, and warning behavior; divide-by-zero, signed overflow, shift counts, and `_Bool` casts are especially sensitive.
- `constant_symbol_value()` trusts only limited initializer forms; over-folding nonlocal/static/accessed symbols would be unsound.
- `expand_conditional()` and logical expansion decide between branch and select using heuristic costs, which can change later IR shape.
- Initializer overlap detection depends on sorted bit offsets and can miss or over-report if `ctype` bit sizes are absent.

## Test/Build Signals
Useful signals include constant-expression tests for integer, float, cast, comma-taint, `_Generic`, conditional, shift, and initializer cases; warning tests for truncation, division by zero, invalid shift, override initializers, and noderef dereference; and IR-generation tests confirming expanded inline calls and selects still linearize correctly. A normal sparse build should compile this file with the rest of parser/evaluator/linearizer objects.
