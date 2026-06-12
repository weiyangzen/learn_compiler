# Research: sources/rust/src/tools/clippy/clippy_lints/src/suspicious_operation_groupings.rs

## Purpose

Implements the nursery `SUSPICIOUS_OPERATION_GROUPINGS` lint, finding groups of similar binary operations whose identifier pairings suggest a typo or copy-paste error.

## Important APIs/Data Structures

Core structures are `BinaryOp`, `IdentLocation`, and `IdentDifference`. Helpers extract chained binary operations and `if` condition operations, compare identifier sequences through `IdentIter`, and generate suggestions by swapping one identifier in the left or right expression.

## Control Flow

`check_expr` ignores expansions, extracts related binary operations, checks all operations together, then checks each operator kind separately. `check_binops` analyzes whether most expressions differ at the same identifier position, with either one no-difference outlier or one double-difference outlier, and emits a suggested replacement for the suspicious operation.

## Dependencies

Depends on rustc AST `EarlyLintPass`, AST utilities for identifier iteration and equality, binary operator metadata, span snippets, deterministic `FxHashSet`, and diagnostic suggestions.

## Integration Points

Runs before type checking because it is structural and typo-oriented. It intentionally cooperates with `eq_op` by avoiding useless equality cases that another lint should catch.

## Risks

The AST matching is heuristic and can false-positive unusual but valid math or boolean logic. Identifier iteration is not a full lockstep AST equivalence algorithm, so the code carefully aborts on many non-ident or multiple-difference cases.

## Test/Build Signals

Tests should cover repeated comparisons such as coordinate equality, mixed operators, unary/paren wrappers, `if` blocks, no-difference and double-difference cases, interactions with `eq_op`, macros, and suggestion applicability.
