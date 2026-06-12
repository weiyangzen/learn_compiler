# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/explicit_counter_loop.rs

## Purpose
This helper implements `EXPLICIT_COUNTER_LOOP`, detecting loops where a variable initialized before the loop is incremented exactly once per iteration and used as a counter. It suggests `enumerate()` or `zip` with a range.

## Important APIs/Data Structures
The helper exposes `check(cx, pat, arg, body, expr, label)`. It uses `IncrementVisitor` and `InitializeVisitor` from the parent `loops` module to find counter variables and their initializers. Suggestion building uses `Range`, `Sugg`, snippets, and integer type inspection.

## Control Flow
The check scans the loop body for increment candidates, then scans the enclosing block to confirm each candidate was initialized before the loop. It requires an integral initializer and records whether it is zero. For zero `usize`-like counters it suggests `iter.enumerate()`. For nonzero or non-usize counters it suggests zipping an open-ended range with the iterator. If the loop pattern is unused and the original iterator is `0..n`, it suggests `(init..).take(n)`. Loop labels are preserved in suggestions.

## Dependencies
Dependencies include the parent loops visitors and snippet helper, HIR traversal, enclosing block lookup, integer constant/literal checks, range recognition, type kind inspection, and diagnostic suggestions.

## Integration Points
The helper is called by the aggregate `loops` pass and emits through `EXPLICIT_COUNTER_LOOP`. It relies on parent-module visitors to define what counts as exactly one increment and one initialization.

## Risks
Counter detection must avoid cases with multiple increments, conditional increments, non-integral initialization, or side effects. Suggestions for typed integer counters can require explicit suffixes and are maybe-incorrect. The range/take special case is narrow by design.

## Test/Build Signals
Tests should cover zero counters, nonzero counters, typed integer counters, loop labels, unused loop variables over ranges, multiple/conditional increments, initialization after the loop, and non-integral counters. Build signals are correct visitor integration with the parent loops module.
