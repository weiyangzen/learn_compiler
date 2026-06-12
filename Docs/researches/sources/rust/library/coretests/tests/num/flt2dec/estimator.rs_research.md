# Research: sources/rust/library/coretests/tests/num/flt2dec/estimator.rs

## Purpose
This file tests the decimal scaling estimator used by float-to-decimal conversion. It verifies that `estimate_scaling_factor(mant, exp)` returns the expected decimal exponent or one less, which is the tolerated approximation contract for the estimator.

## Important APIs and Data Structures
The important API is `core::num::imp::flt2dec::estimator::estimate_scaling_factor`. The local `assert_almost_eq!` macro accepts exact equality or `actual + 1 == expected`, matching the estimator's allowed one-step conservative error.

## Control Flow
`test_estimate_scaling_factor` checks simple decimal boundaries, values around powers of ten after binary scaling by `2^-20`, and extreme binary64 finite limits. It then loops over exponent values from `-1074` through `971`, compares the estimator against `ldexp_f64(1.0, i).log10().ceil()`, and uses a larger step under Miri to keep execution practical.

## Dependencies
The test imports the estimator internals from `core::num::imp::flt2dec::estimator::*` and uses `crate::num::ldexp_f64` to generate binary64 powers of two for expected results.

## Integration Points
This file is a submodule of `flt2dec/mod.rs`. It validates the exponent estimator that both Dragon and Grisu formatting paths rely on when selecting decimal scale.

## Risks
The test compares against host floating-point `log10().ceil()` for the sweep, so it intentionally permits a one-unit tolerance. Miri can be slow over the full exponent range, so reduced stepping may miss intermediate regressions in that configuration.

## Test/Build Signals
Passing tests indicate estimator output remains within its documented tolerance for representative boundaries and the full binary64 exponent range on normal test runners.
