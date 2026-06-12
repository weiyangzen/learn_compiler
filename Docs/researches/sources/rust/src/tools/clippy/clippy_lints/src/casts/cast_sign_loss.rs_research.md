# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/cast_sign_loss.rs

## Purpose
This file implements `CAST_SIGN_LOSS`, warning when signed values are cast to unsigned types or floats are cast to unsigned integers in ways that may lose sign information.

## Important APIs/data structures
It defines sign-analysis helpers: `Sign`, constant signed/unsigned evaluators, method lists for non-negative results, `pow_call_result_sign`, and expression peelers for multiplication/division/remainder/shift and addition chains.

## Control flow
`check` calls `should_lint`. For integral-to-integral casts it requires signed source and unsigned target, then suppresses diagnostics when the expression is provably zero-or-positive through constants, known non-negative methods, pow reasoning, multiplicative/division sign parity, or all-positive addition. Float-to-integral casts lint when the target is unsigned. Diagnostics may suggest explicit sign-cast methods when MSRV allows.

## Dependencies
The file depends on Clippy constant evaluation, expression visitors, method-chain helpers, sign extension utilities, MSRV constants, shared signedness-cast helpers, rustc HIR binary/method forms, and diagnostics.

## Integration points
`casts/mod.rs` calls this in the numeric-source/numeric-target branch. It shares signedness suggestion infrastructure with `cast_possible_wrap`.

## Risks
The sign analysis ignores overflow in several places and is deliberately conservative. Missing a known-positive pattern can cause noise; incorrectly marking a pattern positive could hide a real issue. Method allow-lists must exclude methods that can overflow negative.

## Test/build signals
Tests should cover constants, negative constants, `abs` variants, `pow`, `rem_euclid`, arithmetic expression peeling, float-to-unsigned casts, MSRV suggestions, and overflow-sensitive edge cases.
