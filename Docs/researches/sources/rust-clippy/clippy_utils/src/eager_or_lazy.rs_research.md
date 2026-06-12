# Research: sources/rust-clippy/clippy_utils/src/eager_or_lazy.rs

## Purpose

`eager_or_lazy.rs` estimates whether an expression should be evaluated eagerly or lazily for lints such as `unnecessary_lazy_evaluations`, `or_fun_call`, and `option_if_let_else`.

## Important APIs/Data Structures

- `EagernessSuggestion` ranks outcomes as `Eager`, `NoChange`, `Lazy`, or `ForceNoChange`.
- `fn_eagerness` classifies function/method calls by cost and side-effect risk.
- `expr_eagerness` walks an expression and accumulates the strongest suggestion.
- Public APIs are `switch_to_eager_eval` and `switch_to_lazy_eval`.

## Control Flow

The evaluator starts optimistic at `Eager` and visits expressions. It downgrades or upgrades based on calls, constructors with significant drop, overloaded deref, index operations, arithmetic that may panic, allocation-like constructs, control-flow expressions that cannot move into closures, and const-evaluable expressions. `ForceNoChange` stops traversal for expressions that cannot be safely transformed.

## Dependencies

The file depends on `ConstEvalCtxt`, `FullInt`, type utilities such as `all_predicates_of` and `is_copy`, `is_const_evaluatable`, rustc HIR visitors, type adjustments, diagnostic symbols, and type/lint context APIs.

## Integration Points

Lint implementations call `switch_to_eager_eval` or `switch_to_lazy_eval` before suggesting conversions between closure-based lazy APIs and direct eager expressions.

## Risks

The analysis is heuristic and must be conservative around side effects, expensive calls, panics, overloaded deref, significant drop, and closure movement restrictions. Misclassification can produce suggestions that change behavior or performance.

## Test/Build Signals

Tests should cover cheap literals and primitive operations, const-evaluable calls, expensive or unknown calls, overloaded deref, raw pointers, significant-drop constructors, arithmetic overflow/division/shift risks, indexing, control flow, and closure-incompatible expressions.
