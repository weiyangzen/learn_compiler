# Research: sources/rust/src/tools/clippy/clippy_lints/src/repeat_vec_with_capacity.rs

## Purpose
Implements `REPEAT_VEC_WITH_CAPACITY`, warning that repeated `Vec::with_capacity` expressions lose capacity when cloned by `vec![x; n]` or `iter::repeat`.

## Important APIs/Data Structures
`RepeatVecWithCapacity` stores MSRV. `check_vec_macro` recognizes repeat vec macros with constant length at least two. `check_repeat_fn` recognizes `iter::repeat(Vec::with_capacity(...))`. `emit_lint` centralizes notes and suggestions.

## Control Flow
`check_expr` invokes both pattern checks. The vec macro path suggests `(0..n).map(|_| Vec::with_capacity(...)).collect::<Vec<_>>()`; the iterator path suggests `iter::repeat_with(|| ...)` when MSRV supports it.

## Dependencies
Uses Clippy vec macro parsing, macro matching, const evaluation, function diagnostic ids, std/core path selection, source snippets, and MSRV checks.

## Integration Points
Works with `VecArgs` and diagnostic items shared across vector-related lints. It is late because it needs function resolution.

## Risks
The vec macro check only lints constant repeat counts greater than one. Suggestions are `MaybeIncorrect` because type inference, imports, and intended shared empty vectors may vary.

## Test/Build Signals
Tests should cover vec macro repeat counts 0/1/2+, `iter::repeat`, MSRV for `repeat_with`, std/core paths, macro spans, non-`Vec::with_capacity` repeats, and suggestion formatting.
