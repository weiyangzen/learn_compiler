# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/lanczos.hpp

## Purpose

This header provides Boost.Math's built-in Lanczos coefficient sets used to approximate gamma-family functions. It is a table-heavy implementation: each coefficient family exposes static evaluators for the Lanczos rational sum, an exp(G)-scaled variant, near-1 and near-2 correction sums, and the family-specific `g()` constant. The final `lanczos<Real, Policy>` selector maps requested numeric precision to the smallest suitable coefficient family.

## Important APIs and Data Structures

- `boost::math::lanczos::lanczos_g_near_1_and_2(const L&)` returns the `g()` value used by near-1 and near-2 approximations, with specialized overloads for some multiprecision families.
- Coefficient structs include `lanczos6`, `lanczos11`, `lanczos13`, `lanczos6m24`, `lanczos13m53`, `lanczos17m64`, `lanczos24m113`, `lanczos27MP`, `lanczos35MP`, `lanczos48MP`, `lanczos49MP`, and `lanczos52MP`.
- Each coefficient struct inherits `boost::math::integral_constant<int, bits>` to advertise its usable precision threshold.
- The repeated static methods are `lanczos_sum(z)`, `lanczos_sum_expG_scaled(z)`, `lanczos_sum_near_1(dz)`, `lanczos_sum_near_2(dz)`, and `g()`.
- `undefined_lanczos` is the fallback type selected when the requested precision exceeds all built-in families.
- `lanczos<Real, Policy>::type` is the public selector used by other Boost.Math special functions.

## Control Flow

The coefficient methods are straight-line numeric evaluators. `lanczos_sum` and `lanczos_sum_expG_scaled` declare static numerator and denominator tables, then call `boost::math::tools::evaluate_rational(num, denom, z)`. Lower-precision families use integer denominator tables where possible, while high-precision multiprecision families use `T` denominator constants.

The near-1 and near-2 methods iterate over a `d[]` correction table. `lanczos_sum_near_1(dz)` accumulates `(-d[k-1] * dz) / (k * dz + k * k)`. `lanczos_sum_near_2(dz)` sets `z = dz + 2` and accumulates `(-d[k-1] * dz) / (z + k * z + k * k - 1)`. These paths are designed for gamma/log-gamma code near arguments 1 and 2, where cancellation would otherwise dominate.

The selector computes `target_precision` from `policies::precision<Real, Policy>::type::value`. Non-positive policy precision maps near the maximum integer value so unknown precision avoids accidental low-precision selection. A nested `boost::math::conditional` chain then selects the first coefficient family whose advertised bit precision is at least the target; otherwise it selects `undefined_lanczos`.

At the end of the file, an SSE2 specialization header is conditionally included for suitable non-GPU x86/x64 builds, allowing optimized specializations of selected Lanczos evaluators.

## Dependencies

The header depends on Boost.Math configuration, rational evaluation, type traits, numeric limits, fixed-width integer aliases, and policy precision machinery. Outside NVRTC builds it also uses `BOOST_MATH_BIG_CONSTANT` and `<cstdint>` for high-precision constants.

The code relies on `BOOST_MATH_GPU_ENABLED` to make static evaluators available in GPU-enabled builds, `BOOST_MATH_STATIC` for function-local static tables, `BOOST_MATH_INT_TABLE_TYPE` for integer coefficient storage, and `boost::math::integral_constant`/`boost::math::conditional` for compile-time selection.

## Integration Points

`gamma.hpp` selects `typename lanczos::lanczos<T, Policy>::type` or an evaluation-type variant and calls `Lanczos::lanczos_sum`, `Lanczos::lanczos_sum_expG_scaled`, and `Lanczos::g()` in `tgamma`, log-gamma, gamma-ratio, and incomplete-gamma support code. `detail/lgamma_small.hpp` calls the near-1 and near-2 correction functions and uses `lanczos_g_near_1_and_2`.

`beta.hpp` and distribution detail code, such as hypergeometric PDF evaluation, use `lanczos_sum_expG_scaled` to form stable products and ratios of gamma terms. Multiprecision binding headers provide their own selector specializations and compatible coefficient families, so this header is the default path for built-in floating and multiprecision types supported by the precision chain.

## Risks

The file is dominated by generated numeric constants. A single transcription, suffix, precision, or denominator-table error can cause broad gamma and beta accuracy regressions without obvious compile failures.

The precision selector is order-sensitive. Moving or changing a family's advertised bit count can silently alter the approximation chosen for `float`, `double`, extended precision, or multiprecision types.

`undefined_lanczos` is intentionally only a placeholder. If a caller requests precision beyond `lanczos52MP` and then instantiates gamma code that expects Lanczos methods, the failure appears as a template error rather than a runtime diagnostic.

GPU, NVRTC, float128, and SSE2 configuration branches affect available constants and specializations. Build coverage needs to include both generic and optimized paths because the SSE2 include replaces selected `lanczos13m53` evaluations for `double` and `long double`.

## Test and Build Signals

Useful tests include gamma, lgamma, beta, gamma-ratio, and incomplete-gamma accuracy sweeps across `float`, `double`, `long double`, and available multiprecision types. Boundary tests should focus on arguments near 1 and 2, large positive arguments, and ratio/product cases that depend on the exp(G)-scaled sum.

Build signals include successful standalone inclusion of this header, instantiation of `lanczos<Real, Policy>::type` for representative policies, compilation in GPU-enabled and non-GPU configurations, and x86/x64 builds that exercise the conditional `detail/lanczos_sse2.hpp` specializations.
