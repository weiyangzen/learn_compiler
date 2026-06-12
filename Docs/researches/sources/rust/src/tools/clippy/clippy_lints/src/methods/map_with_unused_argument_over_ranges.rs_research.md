# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/map_with_unused_argument_over_ranges.rs

## Purpose
Detects mapping a closure that ignores its parameter over a range, and suggests using `iter::repeat_n`, `iter::repeat(...).take(...)`, or `iter::repeat_with(...).take(...)`.

## Important APIs/Data Structures
The entry point is `check(cx, ex, receiver, arg, msrv, method_name_span)`. `extract_count_with_applicability` computes or formats the number of range iterations.

## Control Flow
The lint first parses the receiver as a range, then requires a closure whose parameter is unused. It extracts a count from literal or literal-start ranges, including closed-range adjustment. If the body can be eagerly evaluated and `repeat_n` is available, it suggests `repeat_n(body, count)`. Without `repeat_n`, it suggests `repeat(body).take(count)`. For lazy-only expressions, it requires `repeat_with` MSRV and suggests `repeat_with(|| body).take(count)`.

## Dependencies
Uses Clippy diagnostics, MSRV, range parsing, snippet/suggestion helpers, eager/lazy analysis, parameter usage analysis, standard/core path detection, HIR closure bodies, AST range limits, and spans.

## Integration Points
Called from map-method linting when the receiver may be a range. Emits `MAP_WITH_UNUSED_ARGUMENT_OVER_RANGES`.

## Risks
Count extraction is intentionally limited and notes unhandled negative/start-expression cases. Applicability starts as `MaybeIncorrect` because range arithmetic and evaluation timing can be subtle.

## Test/Build Signals
Tests should include open and closed ranges, literal bounds, zero-length ranges, nonzero starts, unused and used params, eager and lazy bodies, and MSRV combinations.
