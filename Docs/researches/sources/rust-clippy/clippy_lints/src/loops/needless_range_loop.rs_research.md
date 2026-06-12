# Research: sources/rust-clippy/clippy_lints/src/loops/needless_range_loop.rs

## Purpose
This submodule implements `NEEDLESS_RANGE_LOOP`, detecting range-index loops where the index is only used to access a single collection and suggesting direct iteration.

## Important APIs/data structures
The entry point is `check(cx, pat, arg, body, expr)`. `VarVisitor` walks the loop body and records direct indexed collections, indirect indexed collections, mutable indexing, non-index uses of the loop variable, and non-index references to the indexed collection. It uses symbol maps and region scopes to ensure the indexed variable outlives the loop variable.

## Control flow
The checker requires a range argument and a single binding pattern. `VarVisitor` walks the body, marking `v[i]` as direct indexing, more complex index expressions as indirect indexing, and any standalone use of the index as `nonindex`. The lint fires only when exactly one named collection is indexed directly and no indirect or unnamed indexing is present. It then rejects collections without an `iter` method, collections also used outside indexing, and mutable cases where skip/take expressions reference the collection. It builds `.skip` and `.take` based on range start/end and suggests either direct iteration or `.enumerate()` if the index is also used elsewhere.

## Dependencies
The file uses HIR visitors, `higher::Range`, type and trait helpers, source snippets, spanless equality, region scope trees, local-use analysis, and rustc indexing trait detection.

## Integration points
`loops/mod.rs` calls this after `manual_slice_fill` and before `explicit_counter_loop`, but only when `manual_memcpy` did not trigger. It can generate placeholder suggestions because the item pattern must be chosen by the user.

## Risks
The visitor must distinguish indexing from ordinary variable use across calls, method receivers, closures, and mutable contexts. It avoids collections declared inside the loop's scope and complex indirect indexing, producing false negatives rather than risky rewrites.

## Test/build signals
Tests should cover `0..len`, nonzero starts, closed ranges, arrays with literal lengths, mutable indexing, index used both for indexing and otherwise, collection used outside indexing, nested indices, method-based indexing, closures, and skip/take ordering.
