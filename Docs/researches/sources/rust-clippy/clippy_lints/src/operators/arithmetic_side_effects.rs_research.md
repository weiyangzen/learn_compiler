# Research: sources/rust-clippy/clippy_lints/src/operators/arithmetic_side_effects.rs

## Purpose
Implements `ARITHMETIC_SIDE_EFFECTS`, warning on arithmetic operations that may overflow, panic, or otherwise have surprising side effects outside configured safe cases.

## Important APIs/Data Structures
`ArithmeticSideEffects` stores allowed binary/unary type sets, current const-body span, disallowed integer method names, and the active reported expression span. Helpers classify allowed operations, nonzero unsigned types, literal integers, source primitive types, and safe widened arithmetic.

## Control Flow
`check_expr` handles binary ops, assign ops, arithmetic trait method calls, selected integer methods, and unary negation. `manage_bin_ops` skips constants, configured types, safe literals, nonzero division/rem, shift operations, and provably safe widened add/mul cases before emitting. Body hooks suppress linting inside const/static bodies, and `expr_span` prevents duplicate nested reports.

## Dependencies
Uses Clippy config, const evaluation, expression peeling, HIR operators/methods, typeck adjusted types, diagnostic symbols, lint allowance checks, and proc-macro filtering.

## Integration Points
Part of the `operators` module and respects user-configured allow lists for arithmetic side effects.

## Risks
Safety classification is heuristic and intentionally conservative. Type-name string matching for allow lists can be sensitive to formatting and generics.

## Test/Build Signals
Tests should cover all arithmetic operators, assignment ops, method forms, configured allow lists, const/static suppression, nonzero division, literal safety cases, widened arithmetic, and duplicate suppression.
