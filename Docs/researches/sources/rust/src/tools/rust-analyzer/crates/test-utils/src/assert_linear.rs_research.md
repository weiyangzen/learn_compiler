# Research: sources/rust/src/tools/rust-analyzer/crates/test-utils/src/assert_linear.rs

## Purpose
Provides a performance-test helper that checks sampled measurements look linear rather than quadratic.

## Important APIs/data structures
`AssertLinear` stores rounds and exposes `next_round` and `sample`. Each `Round` stores samples, a textual plot, and whether it passed linear thresholds. `Drop` panics if all rounds fail.

## Control flow
Tests start rounds, add `(x, y)` samples, and let each round normalize data, fit `y = a + b*x`, compute RMSE/max error, and mark linear when tolerances pass. Up to four rounds reduce VM noise.

## Dependencies
Depends on `stdx::format_to` and standard floating-point operations.

## Integration points
Re-exported by `test-utils/src/lib.rs` as `AssertLinear` for performance regression tests.

## Risks
The heuristic can be noisy, but it retries to avoid false failures. Dropping an instance without starting a round panics.

## Test/build signals
A passing use has at least one round with `rmse < 0.05`, `max_error < 0.1`, and intercept above `-0.1`.
