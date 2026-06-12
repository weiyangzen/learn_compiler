# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/map_unwrap_or_else.rs

## Purpose
Detects `map(f).unwrap_or_else(g)` on `Option` and MSRV-supported `Result`, and suggests `map_or_else(g, f)`.

## Important APIs/Data Structures
The entry point is `check(cx, expr, recv, map_arg, unwrap_arg, msrv) -> bool`. It uses `mutated_variables` to compare mutation sets in the receiver and fallback closure.

## Control Flow
The function classifies the receiver type as `Option` or, with MSRV support, `Result`. It collects variables mutated by the receiver and by the `unwrap_or_else` argument; if the sets intersect, it returns `false` to avoid creating overlapping mutable borrows. If map and unwrap argument spans share syntax context, it emits `MAP_UNWRAP_OR` with `recv.map_or_else(unwrap_arg, map_arg)` and returns `true`.

## Dependencies
Uses Clippy diagnostics, MSRV gates, source snippets, mutation analysis, method/type resolution, HIR expressions, and symbols.

## Integration Points
Part of the `MAP_UNWRAP_OR` lint family, split from `map_unwrap_or.rs` for readability. Called from method-chain handling for `unwrap_or_else`.

## Risks
The main risk is changing borrow timing when both closures mutate the same variable. Mutation-set intersection prevents the most direct problematic cases.

## Test/Build Signals
Tests should cover `Option`, `Result`, old MSRV, same and different syntax contexts, shared mutable variables, unrelated mutations, and nonmatching receiver types.
