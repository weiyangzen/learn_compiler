# Research: sources/sparse/evaluate.c

## Purpose

`evaluate.c` is Sparse's semantic evaluator for C expressions, statements, symbols, types, initializers, and inline asm constraints. It assigns `ctype` to AST nodes, rewrites some expressions into normalized forms, applies C conversion rules, checks type compatibility, and emits diagnostics.

## Important APIs/Data Structures

- Public APIs from `evaluate.h`: `evaluate_expression()`, `evaluate_statement()`, `evaluate_symbol_list()`, and `evaluate_arguments()`.
- Global state: `struct symbol *current_fn` tracks the function being evaluated; `bad_address_space` is used for address-space diagnostics.
- Major helpers classify and transform types: `classify_type()`, `integer_promotion()`, `usual_conversions()`, `type_difference()`, `degenerate()`, `cast_to()`, and `check_assignment_types()`.
- Initializer machinery uses `EXPR_INITIALIZER`, `EXPR_INDEX`, `EXPR_IDENTIFIER`, and `EXPR_POS` nodes to validate and normalize aggregate initializers.

## Control Flow

`evaluate_symbol_list()` iterates symbols, evaluates each with `evaluate_symbol()`, then checks duplicate declarations. `evaluate_symbol()` examines symbol type, evaluates initializers, and evaluates function bodies while setting `current_fn`. `evaluate_expression()` dispatches by expression type and may recursively evaluate children before delegating to operation-specific helpers for binops, comparisons, assignments, pre/post operators, casts, calls, member dereferences, generic selections, sizeof/alignof, and offsetof. `evaluate_statement()` dispatches declarations, returns, expressions, compound statements, control flow, asm, contexts, and ranges.

## Dependencies

The file includes `evaluate.h`, `lib.h`, `allocate.h`, `parse.h`, `token.h`, `symbol.h`, `target.h`, and `expression.h`. It depends heavily on Sparse target globals, symbol/type definitions, expression flags, warning options, diagnostic helpers, builtin operation hooks, arch asm constraint hooks, ptr-list macros, and parser-produced AST shapes.

## Integration Points

Evaluation is the semantic bridge between parsing and later expansion, linearization, analysis, or backend emission. `compile-i386.c`, `example.c`, CSE, and dissection all assume expressions and symbols have coherent types. Builtins integrate through `sym->op->evaluate` and `sym->op->args`. Architecture-specific asm constraints integrate through `arch_target->asm_constraint`.

## Risks

This file mutates AST nodes extensively, including rewriting symbols into dereferences, strings into static array symbols, casts to comparisons for `_Bool`, member access into pointer arithmetic/deref, and designators into position expressions. Re-evaluation hazards are handled by checking existing `ctype`, but mutated nodes make ordering important. Many diagnostics depend on warning globals. Inline asm constraint parsing has several FIXME areas for alternatives, numeric/symbolic matching, and multi-letter constraints. Complex type compatibility logic is sensitive to qualifiers, address spaces, restricted/fouled types, arrays, functions, and transparent unions.

## Test/Build Signals

Strong tests should cover arithmetic promotions, signed/unsigned comparisons, pointer arithmetic/subtraction, null pointer constants, assignments, returns, function calls including variadic and transparent-union cases, casts and address spaces, generic selections, sizeof/alignof/offsetof, aggregate initializers with designators, string initializers, enum mismatch warnings, inline asm operands, labels/goto, and switch/case type checks. Useful signals are expected `ctype`, expression rewrites, diagnostics, and absence of crashes on invalid code.
