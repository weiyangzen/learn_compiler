# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/lambert_w.hpp

## Purpose

This header implements the real-valued Lambert W special functions for Boost.Math: the principal branch `lambert_w0`, the lower real branch `lambert_wm1`, and their first derivatives. The implementation is header-only and template-based so it can serve built-in floating-point types, selected extended types, and Boost.Multiprecision-style user-defined numeric types under Boost.Math policy control.

The numeric strategy combines Fukushima-style rational approximations and lookup-assisted bisection with series expansions around the two difficult regions: `z == 0` for `W0`, and the branch point `z == -exp(-1)` for both real branches. Higher precision paths often compute a double-precision approximation first and then refine with Halley iteration.

## Important APIs and Data Structures

Public APIs in namespace `boost::math`:

- `lambert_w0(T z)` and `lambert_w0(T z, const Policy& pol)` compute the real principal branch for `z >= -e^-1`.
- `lambert_wm1(T z)` and `lambert_wm1(T z, const Policy& pol)` compute the real `W-1` branch for `-e^-1 <= z < 0`, with `z == 0` treated as an overflow toward negative infinity.
- `lambert_w0_prime(T z)` and policy overload compute `W0(z) / (z * (1 + W0(z)))`, with a special value of `1` at `z == 0` and overflow at the branch point.
- `lambert_wm1_prime(T z)` and policy overload use the same derivative formula but report negative overflow at `z == 0` or `z == -e^-1`.

Internal APIs and structures in `boost::math::lambert_w_detail`:

- `lambert_w_halley_step` and `lambert_w_halley_iterate` provide the core iterative refinement for approximate values.
- `schroeder_update` implements Fukushima's fifth-order Schroeder refinement used after lookup-table bisection on the `W-1` branch.
- `lambert_w_singularity_series` evaluates a truncated expansion near `z == -e^-1`, taking parameter `p = sqrt(2 * (e * z + 1))`; callers pass `p` or `-p` to select the side/branch.
- `lambert_w0_small_z` has tag-dispatched overloads for float, double, 80-bit long double, 128-bit long double, float128, and generic multiprecision types. Built-in variants use hard-coded Taylor coefficients; the generic variant starts with a rational polynomial and continues with `boost::math::tools::sum_series`.
- `lambert_w_positive_rational_float`, `lambert_w_negative_rational_float`, `lambert_w_positive_rational_double`, and `lambert_w_negative_rational_double` are piecewise rational approximations for normal float/double `W0` ranges.
- `lambert_wm1_imp` owns all `W-1` branch handling, including domain checks, singularity-series use, tiny-`z` asymptotics, lookup-table bisection, Schroeder update, and high-precision Halley refinement.
- `lambert_w0_small_z_series_term` is a stateful functor used by `sum_series` to extend the generic small-`z` Taylor expansion to the precision requested by the active policy.

The file also defines `lookup_t = double` for lookup-table calculations and imports data from `boost/math/special_functions/detail/lambert_w_lookup_table.ipp`, notably `wm1zs`, `wm1es`, `halves`, and `sqrtwm1s`.

## Control Flow

For `lambert_w0`, the public wrapper first promotes the argument with `tools::promote_args<T>::type`, computes the active policy precision, and dispatches to `lambert_w0_imp` with one of three tags: extended/variable precision, float-like precision, or double-like precision.

The float and double `W0` implementations handle NaN and infinity first. They then route `z >= 0.05` through positive rational approximations, reject values below `-e^-1`, return exactly `-1` at the branch point, and use negative rational approximations or the singularity series for negative in-domain values. Small values near zero call `lambert_w0_small_z`.

The extended-precision `W0` path handles NaN, small `abs(z) <= 0.05`, values larger than `double::max`, and values very near `-e^-1` before the normal path. In the normal path it computes a double approximation by reusing the double implementation, then performs either one Halley step or a full Halley iteration depending on policy precision. For extremely large finite values it uses the asymptotic approximation `log(z) - log(log(z)) + log(log(z)) / log(z)` before Halley iteration.

For `lambert_wm1`, `lambert_wm1_imp` rejects integral internal types via `static_assert`, then checks NaN, infinity, zero, denormalized values when supported, positive values, the branch point, and values less than `-e^-1`. Near the branch point it evaluates the singularity series with negative `p`, and for precision above double it follows with Halley refinement.

For less singular `W-1` inputs, very tiny negative `z` values at or above the last lookup-table threshold use the logarithmic asymptotic approximation followed by Halley iteration. Higher-precision types otherwise first recurse through a forced double approximation under a 50-bit policy and then refine at full precision. Double-or-lower precision types use `wm1zs` to find an integer bracket, perform a fixed number of Fukushima bisection steps using lookup helpers, and finish with `schroeder_update`.

Derivative functions are thin wrappers: they delegate branch computation to `lambert_w0` or `lambert_wm1` after handling singular derivative points.

## Dependencies

The header depends on Boost.Math configuration, policies, promotion, floating-point classification, constants, compile-time powers, series summation, rational/polynomial evaluation, precision helpers, and large constants. It includes:

- `boost/math/policies/error_handling.hpp` and `boost/math/policies/policy.hpp` for domain/overflow/evaluation errors, policy precision, epsilon, and series-iteration limits.
- `boost/math/tools/promotion.hpp` for public argument/result promotion.
- `boost/math/special_functions/fpclassify.hpp` and `boost/math/special_functions/next.hpp` for NaN/infinity/normal/denormal handling and diagnostics support.
- `boost/math/constants/constants.hpp` for `e<T>()` and `exp_minus_one<T>()`.
- `boost/math/special_functions/pow.hpp`, `boost/math/tools/series.hpp`, and `boost/math/tools/rational.hpp` for generic series and approximation evaluation.
- `boost/math/tools/big_constant.hpp` for high-precision literal coefficients.
- `boost/lexical_cast.hpp` outside `BOOST_MATH_STANDALONE`, used by `must_reduce_to_double` for types not directly constructible as `double`.
- Standard `<limits>`, `<cmath>`, `<type_traits>`, and `<cstdint>`.

The implementation assumes the companion lookup table include exists and exposes the expected `lambert_w_lookup` names. It also contains optional float128 support guarded by `BOOST_HAS_FLOAT128` and a GCC `BOOST_MATH_USE_FLOAT128` system-header warning workaround.

## Integration Points

This file is a public Boost.Math special-function header. Other code integrates by including it and calling the `boost::math` APIs, optionally passing a Boost.Math policy to control precision, error behavior, and maximum series iterations.

Internally, it integrates tightly with Boost.Math's generic numeric framework:

- Public functions rely on `tools::promote_args` so integer and expression-template arguments become a suitable floating type at the API boundary.
- Precision dispatch is based on `policies::precision`, `policies::digits`, and `std::numeric_limits`, not simply on the C++ type name.
- Error handling is policy-controlled through `raise_domain_error`, `raise_overflow_error`, and `raise_evaluation_error`.
- Multiprecision and user-defined types are supported where they provide the needed arithmetic, transcendental functions, `numeric_limits`, and either direct or lexical conversion to `double` for approximation paths.
- Diagnostic instrumentation can be enabled with `BOOST_MATH_INSTRUMENT_LAMBERT_W_*` macros, but this requires the normally commented diagnostic includes such as `<iostream>` and sometimes `<typeinfo>` to be available through the including context or added for diagnostic builds.

## Risks

The implementation is numerically delicate at domain boundaries. Exact comparisons to `-exp_minus_one<T>()`, `0`, and table thresholds determine whether results are returned, refined, or reported as errors. Small changes to constants, promotion behavior, or precision tags can alter branch selection and last-bit accuracy.

The piecewise rational approximations contain many hard-coded coefficients and range thresholds. A transcription error or a change in literal suffix behavior could degrade accuracy only in a narrow input interval. The file also has a visible suspicious coefficient in the 128-bit long double small-`z` path: `5.205208333333...` where other paths use `5.208333333333...` for the same Taylor term; this may be intentional historical data or a latent typo, but it is a point to verify before modifying that region.

The generic and high-precision paths often reduce to double for an initial approximation. That is intentional for speed, but it depends on Halley refinement converging reliably from the reduced estimate. `must_reduce_to_double` cannot operate in standalone mode for unsupported non-arithmetic types and intentionally trips a `static_assert` there.

`W-1` handling has several special risks: denormal inputs raise overflow, `z == 0` returns negative overflow, values very close to zero use a logarithmic asymptotic guess, and lookup-table bisection assumes the included table data and fixed bisection counts remain consistent with Fukushima's error target.

The instrumentation macros refer to diagnostic stream and type facilities that are not included in the normal build. Enabling them may require local include changes and can expose code that is not part of routine coverage.

## Test and Build Signals

The header is intended to compile as part of Boost.Math's header-only special-function surface. Direct compile signals visible in the file include include guards, `BOOST_MATH_STANDALONE` handling, C++03 warning support, float128 guards, and static assertions for unsupported platform/type combinations.

Coverage annotations such as `LCOV_EXCL_START`, `LCOV_EXCL_STOP`, and `LCOV_EXCL_LINE` show that Boost's tests are expected to cover most approximation paths while excluding generated coefficient blocks, platform-specific float128 fallbacks, and hard-to-trigger logic-error branches.

Runtime validation signals are policy-driven. The generic small-`z` series calls `policies::check_series_iterations` after `sum_series`, so tests should exercise policy iteration limits as well as nominal convergence. Domain and overflow tests should cover NaN, infinities, values below `-e^-1`, exact branch-point values, zero on `W-1`, denormal negative inputs when the type supports denormals, and derivative singularities.

Accuracy tests should be interval-focused rather than only spot checks: positive `W0` rational ranges, negative `W0` rational ranges, `abs(z) < 0.05`, neighborhoods around `-e^-1`, very large `W0` arguments, lookup-table boundaries for `W-1`, and tiny negative `W-1` arguments all use different algorithms. Extended and multiprecision builds should additionally verify that the double-initial-guess plus Halley refinement path reaches the requested precision.
