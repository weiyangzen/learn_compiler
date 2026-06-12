# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/needless_range_loop.rs

## Purpose
This file implements `NEEDLESS_RANGE_LOOP`, detecting loops over numeric ranges where the loop variable is used primarily to index a single collection and an iterator would be clearer.

## Important APIs/Data Structures
The main API is `check(cx, pat, arg, body, expr)`. `VarVisitor` gathers how the loop variable is used: direct indexing, indirect indexing, mutable indexing, non-index uses, direct variable references, and references to the indexed container.

## Control Flow
The check requires a range argument with an explicit start and a simple binding pattern. `VarVisitor` walks the body and the lint proceeds only if exactly one named container is directly indexed, no indirect/literal indexing was seen, the container has an iterator method, and the container is not also used independently. It derives `.skip(...)` and `.take(...)` from the range start/end, chooses `iter` or `iter_mut`, and suggests either replacing the loop variable with `<item>` or using `enumerate()` if the index variable also appears outside indexing.

## Dependencies
It depends on `higher::Range`, `SpanlessEq`, `has_iter_method`, local-use analysis, region scope information, HIR visitor traversal, type inspection, and snippet/Sugg utilities.

## Integration Points
Called by `Loops::check_for_loop` only when `manual_memcpy` did not lint. It shares control-flow ordering with `manual_slice_fill` and `explicit_counter_loop`.

## Risks
The visitor is intentionally conservative. It rejects indirect indexing, multiple containers, array literals, container references outside indexing, and cases where mutable iteration could conflict with start/take expressions. Suggestions use placeholders and are not machine-applicable.

## Test/Build Signals
Tests should cover `0..vec.len()`, nonzero starts, inclusive ranges, array length constants, mutable element updates, index also used in output, nested indexing, direct container references, and containers without `.iter()`.
