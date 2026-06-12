# Research: sources/rust-clippy/clippy_lints/src/ranges.rs

## Purpose
This file implements range-related lints: `MANUAL_RANGE_CONTAINS`, `RANGE_MINUS_ONE`, `RANGE_PLUS_ONE`, and `REVERSED_EMPTY_RANGES`. It improves readability for manual bound checks, suggests safer range forms, and flags constant empty or reversed ranges.

## Important APIs/Data Structures
`Ranges` stores MSRV. `RangeBounds` records a comparison's constant value, local id, spans, ordering, and inclusiveness. Important helpers include `check_possible_range_contains`, `check_range_bounds`, `can_switch_ranges`, `check_range_switch`, `check_reversed_empty_range`, `y_plus_one`, and `y_minus_one`.

## Control Flow
`check_expr` first examines binary `&&`, `&`, `||`, and `|` expressions for paired comparisons on the same local, then checks each expression as a possible range. Range switch suggestions are gated by `can_switch_ranges`, which validates iterator, `IntoIterator`, `RangeBounds`, function argument, or indexing use sites. Empty/reversed checks use constant evaluation on integer range endpoints.

## Dependencies
The implementation uses `clippy_utils` constant evaluation, higher-level range/for-loop helpers, type predicates, source snippets, MSRV support, and parent/use-site discovery. It also depends on rustc type predicates, lang items, `RangeLimits`, and spans.

## Integration Points
The pass is registered as `Ranges` over four lints. It participates in general expression traversal and uses diagnostic item names for iterator/range traits and index traits.

## Risks
Range rewrites can change type obligations or indexing behavior, so `can_switch_ranges` is deliberately conservative. Manual range contains suggestions depend on constant ordering and correct span reconstruction, especially for chained comparisons and parenthesized expressions.

## Test/Build Signals
Tests should cover inclusive/exclusive comparisons, negated range contains, chained boolean expressions, const contexts, indexing, for loops, iterator calls, `N..N` behavior, and MSRV gating for `contains`. Build issues would surface around range HIR helpers or type predicate APIs.
