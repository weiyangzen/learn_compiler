# Research: sources/rust/src/tools/clippy/clippy_lints/src/ranges.rs

## Purpose
Implements range-related lints: `MANUAL_RANGE_CONTAINS`, `RANGE_MINUS_ONE`, `RANGE_PLUS_ONE`, and `REVERSED_EMPTY_RANGES`. It improves readability for manual bounds checks and flags constant empty or reversed ranges.

## Important APIs/Data Structures
`Ranges` stores MSRV. `RangeBounds` records comparison value, local id, spans, ordering, and inclusiveness. Important helpers are `check_possible_range_contains`, `check_range_bounds`, `can_switch_ranges`, `check_range_switch`, `check_reversed_empty_range`, `y_plus_one`, and `y_minus_one`.

## Control Flow
`check_expr` first inspects binary `&&`, `||`, bit-and, and bit-or comparisons for `contains` patterns when MSRV permits. It then checks exclusive `y + 1`, inclusive `y - 1`, and reversed constant ranges. Range switching is only suggested when use-site analysis says the replacement range type is acceptable.

## Dependencies
Uses `clippy_utils` constant evaluation, HIR range extraction, source snippets, MSRV checks, type trait checks, expression-use-site discovery, and rustc range limits, type predicates, lang items, and syntax contexts.

## Integration Points
The pass is registered under one `Ranges` lint pass containing four lints. It relies on rustc type information for iterator, `IntoIterator`, `RangeBounds`, and indexing contexts.

## Risks
False positives can occur if switched range obligations differ subtly from the original. Suggestions also depend on correct source spans, parenthesization, const evaluation, and preserving indexing semantics.

## Test/Build Signals
Tests should cover manual contains forms, negated contains, nested same-precedence comparisons, MSRV, range use in loops/method calls/function args/indexing, equal ranges, reversed indexing ranges, and signed/unsigned constants.
