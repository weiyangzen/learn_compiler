# Research: sources/rust/compiler/rustc_ast_pretty/src/pprust/state/expr.rs

## Purpose
This file implements expression pretty-printing for `State`. It converts `rustc_ast::Expr` variants into Rust source while preserving parse meaning through precedence-aware parentheses, condition-position rules, statement-boundary fixups, and expression-specific formatting.

## Important APIs and Data Structures
The main API is `State::print_expr`, which delegates to `print_expr_outer_attr_style`. Helpers cover condition expressions, calls, method calls, binary and unary operators, address-of expressions, arrays, repeats, structs, tuples, closures, loops, matches, format arguments, and inline expression details. It uses `FixupContext` to decide when subexpressions require parentheses and `ExprPrecedence`/`Fixity` from `rustc_ast::util::parser` for operator binding.

## Control Flow
Expression printing starts in `print_expr`, optionally handles outer attributes, computes whether the whole expression needs parentheses, then matches on `ExprKind`. Compound expressions call specialized helpers: `print_if` recurses through `else if`; `print_expr_call` and `print_expr_method_call` adjust the leftmost fixup context for callees/receivers; `print_expr_binary` compares precedences for both sides; block-like expressions delegate to block printers in `state.rs`; match arms use match-arm fixup rules. Format argument reconstruction is handled by local helpers near the end of the file.

## Dependencies
The file depends on `rustc_ast` expression, literal, format, closure, loop, and inline-asm types; `rustc_ast::util::classify` and parser precedence helpers; `itertools` position helpers; local `PrintState` and `State`; and `FixupContext` from `fixup.rs`.

## Integration Points
Statement and block printers in `state.rs` call `print_expr_outer_attr_style` with `FixupContext::new_stmt`. Item printing in `item.rs` uses expression printing for const/static bodies, enum discriminants, inline asm, and where-predicate expressions. `FixupContext` is the integration layer that keeps expression output parseable across statement, condition, and match-arm contexts.

## Risks
Most risk is in semantic preservation: missing parentheses around block-like callees, exterior struct literals in conditions, `return`/`break` near operators, or casts before `<`/`<<` can change parser interpretation. Attribute placement on block-like and closure expressions is delicate. Format-string reconstruction and inline assembly operand reordering must remain aligned with AST invariants.

## Test/Build Signals
Round-trip parser tests are the strongest signal for this file. Focused coverage should include calls on block-like expressions, `if let`/match guard scrutinees, binary operator precedence, closure and jump expressions in operator contexts, struct literals in conditions, format args, and inline asm operand ordering.
