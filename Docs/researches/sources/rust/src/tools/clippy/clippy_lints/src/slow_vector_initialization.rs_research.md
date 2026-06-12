# Research: sources/rust/src/tools/clippy/clippy_lints/src/slow_vector_initialization.rs

## Purpose

Implements the perf `SLOW_VECTOR_INITIALIZATION` lint, replacing slow zero-fill idioms with `vec![0; len]`.

## Important APIs/Data Structures

`VecAllocation` records the local id, allocation expression, and size state. `InitializedSize` distinguishes `Vec::with_capacity(len)` from `Vec::new()`. `InitializationType` records `resize` and `extend(repeat(0).take(len))`. `VectorInitializationVisitor` searches the enclosing block after the allocation.

## Control Flow

`check_stmt` handles `let mut v = Vec::new()` or `with_capacity`, while `check_expr` handles reassignment. After finding an allocation, `search_initialization` visits the enclosing block, marks the allocation point, and only checks the next relevant statement or nested first statement. It lints `resize(len, 0)` and `extend(repeat(0).take(len))` when the length matches the allocation size or capacity.

## Dependencies

Depends on HIR visitors, local-id resolution, diagnostic items for `Vec::new`, `Vec::with_capacity`, and `iter::repeat`, spanless expression equality, macro matching for `vec!`, source comment detection, and suggestion construction.

## Integration Points

Integrates with block-local statement analysis and only rewrites contiguous allocation-plus-fill sequences. It respects macro expansion rules, allowing `vec![]` recognition while ignoring most macro-generated allocations.

## Risks

The analysis is intentionally local and can miss non-adjacent or control-flow-dependent initialization. Suggestions replace a span from allocation through fill; comments in that span lower applicability. Length equality is syntactic/spanless, so semantically equal but syntactically different lengths may be missed.

## Test/Build Signals

Tests should cover `Vec::new().resize`, `with_capacity().resize`, `extend(repeat(0).take())`, capacity-based lengths, reassignment, comments in replacement spans, macros, nonzero fills, nonmatching lengths, and nested blocks.
