# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/map_collect_result_unit.rs

## Purpose
Detects `.map(f).collect::<Result<(), _>>()` and suggests `.try_for_each(f)`, which directly models fallible side-effect iteration.

## Important APIs/Data Structures
The entry point is `check(cx, expr, iter, map_fn)`. It inspects the collected expression type and the first type argument of `Result`.

## Control Flow
The function obtains the type of the `collect` expression. If it is `Result` and the success type is unit, it emits `MAP_COLLECT_RESULT_UNIT` with a suggestion built from the original iterator expression and map function source snippets.

## Dependencies
Uses Clippy diagnostics, source snippets, diagnostic type names, rustc HIR expressions, and rustc ADT type arguments.

## Integration Points
Called by method-chain analysis when `collect` follows `map`. Emits the parent lint declaration.

## Risks
The lint assumes the `map` function returns a result-like value appropriate for `try_for_each`. Since the collected type is `Result<(), _>`, this is usually valid, but complex inference could affect applicability.

## Test/Build Signals
Tests should include explicit and inferred `Result<(), E>` collects, non-unit success types, non-Result collects, and closures/function paths as map functions.
