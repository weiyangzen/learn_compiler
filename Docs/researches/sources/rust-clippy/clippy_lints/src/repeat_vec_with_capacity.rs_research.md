# Research: sources/rust-clippy/clippy_lints/src/repeat_vec_with_capacity.rs

## Purpose
This file implements `REPEAT_VEC_WITH_CAPACITY`, which warns when `Vec::with_capacity` is repeated with `vec![x; n]` or `iter::repeat(x)`, because cloning a `Vec` does not preserve its capacity.

## Important APIs/Data Structures
`RepeatVecWithCapacity` stores MSRV. `check_vec_macro` detects `vec![Vec::with_capacity(x); n]`, `check_repeat_fn` detects `iter::repeat(Vec::with_capacity(x))`, and `emit_lint` centralizes notes and suggestions.

## Control Flow
`check_expr` runs both detectors. The vector macro detector requires a repeat macro, a repeated expression whose function def id is `vec_with_capacity`, and a constant repeat length of at least two. The iterator detector requires `iter_repeat`, `vec_with_capacity`, non-expansion spans, `std` or `core` context, and an MSRV supporting `repeat_with`.

## Dependencies
It uses Clippy config/MSRV, constant evaluation, vector macro parsing, macro matching, diagnostic symbols, function def-id lookup, snippets, and late lint APIs.

## Integration Points
The lint relies on shared `VecArgs` parsing and diagnostic item names for `Vec::with_capacity` and `iter::repeat`.

## Risks
The suggested replacement changes construction from cloning to repeated closure execution, which is usually intended but may affect side effects in the capacity expression. Suggestions are `MaybeIncorrect`.

## Test/Build Signals
Tests should cover `vec!` repeat lengths 0, 1, and many; `iter::repeat`; MSRV gating for `repeat_with`; macro expansions; `std` versus `core`; and non-`Vec::with_capacity` repeats. Build risks are symbol and vector macro parser changes.
