# Research: sources/rust-clippy/clippy_lints/src/no_effect.rs

## Purpose
Implements three related lints for statements and bindings that execute but have no observable effect: `NO_EFFECT`, `NO_EFFECT_UNDERSCORE_BINDING`, and `UNNECESSARY_OPERATION`.

## Important APIs/Data Structures
`NoEffect` stores underscore binding spans by `HirId` and a scope stack of local bindings. Helpers `has_no_effect`, `reduce_expression`, `is_operator_overridden`, and `check_unnecessary_operation` drive classification.

## Control Flow
`check_stmt` first looks for semicolon statements whose peeled expression has no effect, with a special “did you mean to return it?” suggestion for final statements matching the return type. It separately tracks underscore-prefixed bindings initialized by effect-free expressions and emits at block exit only if the binding is never used. `UNNECESSARY_OPERATION` reduces outer operations to their side-effect-bearing subexpressions.

## Dependencies
Uses HIR statements/expressions, typeck, significant-drop checks, lint allowance checks, source spans, const-context detection, and rustc inference for async future output.

## Integration Points
Interacts with rustc's `path_statements` lint and Clippy derived-code filtering.

## Risks
Operator overloading and significant drops are conservative blockers. Reductions for indexing, constructors, casts, and blocks must avoid hiding panics or unsafe semantics.

## Test/Build Signals
Tests should cover literals, paths with drop, constructors, underscore bindings, final return suggestions, unsafe blocks, indexing assertions, overloaded operators, macros, and derived code.
