# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_repeat_n.rs

## Purpose
Detects `std::iter::repeat(x).take(n)` and suggests `std::iter::repeat_n(x, n)` when available.

## Important APIs/Data Structures
The entry point is `check(cx, expr, repeat_expr, take_arg, msrv)`. It uses `fn_def_id` to confirm the inner call is the diagnostic item `iter_repeat`.

## Control Flow
The lint rejects macro-expanded spans, confirms `take` is an `Iterator` method, matches `repeat(arg)`, rejects contexts where the expression type is unified, obtains `std` or `core`, and gates on the `REPEAT_N` MSRV. It emits `MANUAL_REPEAT_N` with `iter::repeat_n(repeat_arg, take_arg)`.

## Dependencies
Uses Clippy diagnostics, MSRV, snippets, use-site type-unification analysis, standard/core path detection, HIR call matching, and diagnostic symbols.

## Integration Points
Called for `take` method chains where the receiver may be `repeat(...)`. Emits through the parent methods lint module.

## Risks
Type inference may differ between `repeat().take()` and `repeat_n`, so the use-site unification guard prevents some problematic rewrites.

## Test/Build Signals
Tests should cover `std` and `core`, macro expansions, type-inferred contexts, old MSRV, dynamic counts, and non-`repeat` receivers.
