# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/lgamma_small.hpp

## Purpose
Implements small-argument approximations for `log(gamma(z))` in Boost.Math. It selects rational approximations around key roots/minima for common precisions and falls back to gamma/Lanczos-based evaluation when no specialized table is available.

## Important APIs/Data Structures
- Forward declarations of `detail::gamma_imp` allow fallback computation through the gamma implementation.
- `detail::lgamma_small_imp<T, Policy, Lanczos>(..., integral_constant<int, 64>, ...)` handles 64-bit precision rational approximations.
- A 113-bit specialization is enabled for non-GPU high-precision builds.
- `integral_constant<int, 0>` fallback delegates to `log(gamma_imp(...))` with recurrence adjustments.
- Coefficient arrays `P`, `Q`, and constants such as `Y` encode approximation windows.

## Control Flow
- Each specialization first handles tiny `z`, exact `z == 1` or `z == 2`, and recurrence shifts for `z > 2`.
- For the main small range, the implementation branches around intervals below one, around `1.5`, around roots/minima, and up toward three.
- Rational approximations are evaluated with `tools::evaluate_polynomial`/`evaluate_rational`, then adjusted by logs of recurrence factors when the input was shifted.
- The generic fallback uses recurrence to map into a stable range, computes gamma through the supplied Lanczos type, then takes the logarithm.

## Dependencies
- Includes Boost.Math config, big constants, type traits, precision, and `special_functions/lanczos.hpp`.
- Uses `BOOST_MATH_BIG_CONSTANT` for coefficient precision and `BOOST_MATH_INSTRUMENT_CODE` hooks for diagnostics.
- Conditional `__float128` support is gated by GCC and `BOOST_MATH_USE_FLOAT128`; 113-bit code is omitted under GPU support.

## Integration Points
- Called by the broader gamma/log-gamma implementation when arguments are in the small positive range.
- Shares the Lanczos policy infrastructure used throughout Boost.Math gamma and beta functions.
- The fallback specialization keeps unsupported precision types functional, even when optimized rational tables are unavailable.

## Risks
- Approximation intervals and constants are tightly coupled; changing a boundary or coefficient can create discontinuities near roots and minima.
- Tiny-`z` handling returns `-log(z)`, so underflow/denormal behavior depends on the caller's type and policy.
- High-precision and GPU builds compile different code, which can mask platform-specific regressions.

## Test/Build Signals
- Tests should cover `z` near zero, exactly one and two, values around the gamma minimum/root-sensitive intervals, and values just below/above each branch boundary.
- Build coverage should include double, long double/extended, `__float128` when available, and GPU-guarded builds.
- Numerical tests should compare against high-precision log-gamma references and verify continuity across recurrence shifts.
