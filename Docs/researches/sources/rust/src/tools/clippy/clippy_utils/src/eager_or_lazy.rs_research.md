# Research: sources/rust/src/tools/clippy/clippy_utils/src/eager_or_lazy.rs

## Purpose
This module decides whether an eagerly evaluated expression should become lazy, or a lazy expression should become eager, for lints such as unnecessary lazy evaluations and eager function calls.

## Important APIs/Data Structures
`EagernessSuggestion` ranks outcomes as `Eager`, `NoChange`, `Lazy`, or `ForceNoChange`, with bit-or selecting the more conservative/lazier result. Public APIs are `switch_to_eager_eval` and `switch_to_lazy_eval`.

## Control Flow
`expr_eagerness` walks an expression with a visitor. It marks cheap primitives, literals, const-evaluable calls, and selected standard methods as eager/no-change, while calls, loops, allocation-like constructs, unknown functions, and expensive operations tend toward lazy. It refuses changes for expressions that cannot move into closures or may change behavior, such as control-flow expressions, significant-drop constructors, unsafe raw pointer derefs, overflow-sensitive arithmetic, and overloaded deref adjustments.

## Dependencies
The module uses `ConstEvalCtxt`, `FullInt`, type predicates, const-evaluatable checks, rustc HIR/type adjustment APIs, and diagnostic symbols.

## Integration Points
Clippy lints call the two public booleans to decide whether to suggest closure wrapping or unwrapping.

## Risks
This is heuristic and semantics-sensitive. Misclassifying side effects, drop behavior, overflow, or custom deref/operator behavior could produce behavior-changing suggestions.

## Test/Build Signals
Tests should include cheap primitive expressions, const-evaluable calls, significant-drop constructors, overloaded derefs, raw pointer derefs, division/shift/overflow cases, and control-flow expressions.
