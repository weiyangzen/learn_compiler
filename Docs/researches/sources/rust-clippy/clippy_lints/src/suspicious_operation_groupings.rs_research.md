# Research: sources/rust-clippy/clippy_lints/src/suspicious_operation_groupings.rs

## Purpose
Implements the `SUSPICIOUS_OPERATION_GROUPINGS` nursery lint. It searches nearby binary operations for identifier patterns that look like copy/paste mistakes, such as comparing `self.x` to `other.y` among otherwise aligned comparisons.

## Important APIs/Data Structures
`BinaryOp` stores an operator, span, and left/right AST expressions. `IdentLocation` identifies an ordinal identifier position inside expressions. `IdentDifference` classifies two expressions as having no, single, double, multiple, or non-identifier differences. Helper functions use `IdentIter`, `FxHashSet`, and source snippets to build replacement suggestions.

## Control Flow
`check_expr` skips expansions, extracts related binary operations from chained expressions and if-condition blocks, then checks all operations together and per operator kind. `check_binops` compares identifier differences across the group, records expected differing identifier positions, and emits suggestions for either an expression with no expected difference or one with a double difference. Suggestion helpers replace the suspicious identifier while preserving surrounding source text.

## Dependencies
This is an early AST lint using rustc AST expression kinds, Clippy AST utilities (`IdentIter`, `eq_id`, `is_useless_with_eq_exprs`), span snippets, and deterministic hash sets.

## Integration Points
It intentionally avoids cases already covered by equality/self-comparison lints through `is_useless_with_eq_exprs`. Running early lets it inspect syntactic grouping before type information is available.

## Risks
The core heuristic depends on identifier order, not full semantic structure. Complex expressions, non-ident differences, and multiple differences are abandoned to avoid noisy false positives, but unusual legitimate code may still look suspicious.

## Test/Build Signals
No inline tests are present. UI tests should cover chained boolean/equality groups, if-condition extraction, per-operator grouping, no-difference and double-difference suggestions, macro exclusions, and interactions with `eq_op`-style cases.
