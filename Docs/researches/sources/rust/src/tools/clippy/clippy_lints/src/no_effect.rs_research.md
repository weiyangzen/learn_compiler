# Research: sources/rust/src/tools/clippy/clippy_lints/src/no_effect.rs

## Purpose
Implements `NO_EFFECT`, `NO_EFFECT_UNDERSCORE_BINDING`, and `UNNECESSARY_OPERATION` for statements and underscore bindings that execute but have no observable effect.

## Important APIs/data structures
`NoEffect` tracks underscore-prefixed locals in `underscore_bindings` and a block stack of local binding IDs. `has_no_effect`, `reduce_expression`, and `is_operator_overridden` classify expressions and reduce outer no-op operations to meaningful subexpressions.

## Control flow
`check_stmt` first attempts the no-effect statement/binding lint, then checks reducible unnecessary operations. Block enter/exit manages underscore binding scope and emits after a block if the binding was never used. `check_expr` removes underscore bindings once referenced.

## Dependencies
Uses HIR statement/expression kinds, typeck method-call data, drop/significant-drop checks, source span text, constant-context detection, lint allow checks, and rustc return-type inference for a possible `return` help.

## Integration points
Runs as a late lint with block-scoped state and depends on type information to avoid linting expressions whose drop or overloaded operators may have side effects.

## Risks
Side-effect analysis is conservative but still heuristic. Overloaded operators, significant drop, unsafe blocks, macros, derived code, and const contexts all affect whether diagnostics are emitted.

## Test/build signals
Tests should cover literals, tuples, arrays, struct literals, constructor calls, indexing reductions, final-expression return help, underscore binding use/non-use, overloaded operators, and drop types.
