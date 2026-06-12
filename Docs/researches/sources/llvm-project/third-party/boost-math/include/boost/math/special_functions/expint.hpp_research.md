# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/expint.hpp

## Purpose

This header implements Boost.Math exponential integral functions. It supports the single-argument exponential integral `expint(z)` and the generalized `expint(n, z)` form, with policy-aware overloads.

The implementation uses multiple numerical strategies: rational approximations for `E1`, continued fractions for large/general `E_n`, finite series near small arguments, and piecewise rational/asymptotic approximations for `Ei(z)` at different precisions.

## Important APIs and Data Structures

Public APIs:

- `expint(T z)` computes the single-argument exponential integral.
- `expint(T z, Policy const&)` computes it with explicit policy control.
- `expint(unsigned n, T z)` computes the generalized exponential integral.
- `expint(unsigned n, T z, Policy const&)` computes the generalized form with explicit policy control.
- Dispatch helpers distinguish a policy second argument from a numeric `n`/`z` combination.

Internal APIs and structures:

- `detail::expint_1_rational(z, tag)` provides precision-specific rational approximations for `E1`.
- `detail::expint_fraction` and `expint_as_fraction(n, z, pol)` evaluate a continued fraction.
- `detail::expint_series` and `expint_as_series(n, z, pol)` evaluate a small-argument series.
- `detail::expint_imp(n, z, pol, tag)` implements generalized `E_n(z)`.
- `detail::expint_i_series`, `expint_i_as_series`, and `expint_i_imp(z, pol, tag)` implement `Ei(z)`.
- Separate helper functions split the 113-bit `Ei` approximation into interval-specific sections.

Important type machinery:

- `tools::promote_args`, `policies::evaluation`, `policies::precision`, and `policies::normalise` implement Boost.Math return and evaluation behavior.
- Precision tags choose between 53-, 64-, 113-bit, and generic code paths.

## Control Flow

For `expint(n, z)`, the wrapper promotes/casts `z` and calls `detail::expint_imp`. The implementation rejects negative `z`, handles `z == 0` as overflow for `n == 1` or `1/(n-1)` otherwise, then chooses an algorithm. `n == 0` has a direct exponential form. `n == 1` can use the precision-specific `E1` rational approximations. Other cases choose between continued fraction and series based on argument size and convergence considerations.

For single-argument `expint(z)`, the implementation computes `Ei(z)`. Negative `z` maps to `-E1(-z)`, zero raises negative overflow, and positive `z` is evaluated by `expint_i_imp`. The 53-, 64-, and 113-bit paths have piecewise intervals: low positive values use rational approximations plus logarithmic terms, midrange intervals use coefficient tables, and large values use asymptotic expansions scaled by `exp(z)` with overflow checks.

Series and continued-fraction helpers use policy-controlled maximum iteration counts and call Boost.Math iteration checks.

## Dependencies

This header depends on Boost.Math tools for rational evaluation, continued fractions, series summation, precision selection, constants, `log`, `exp`, error handling, and type promotion. The visible code relies heavily on `tools::evaluate_polynomial`, `tools::continued_fraction_b`, `tools::sum_series`, `policies::get_max_series_iterations`, and `policies::check_series_iterations`.

## Integration Points

`expint.hpp` is a public Boost.Math special-function header and follows the same policy-forwarding pattern as `erf.hpp` and `expm1.hpp`. It is independent of the elliptic-integral cluster in this work item.

The generalized and single-argument APIs share lower-level pieces through the relation between negative `Ei` input and `E1`, so changes to `expint_imp(1, z, ...)` affect `expint(z)` for negative `z`.

## Risks

The implementation is dominated by piecewise approximation tables. Interval boundaries such as `z <= 6`, `10`, `20`, `40`, and the more detailed 113-bit ranges are accuracy-critical. Large positive `Ei(z)` needs careful overflow checking around `exp(z)` and scaled asymptotic factors.

The generalized `E_n` selection between series and continued fraction affects convergence and speed. Policy iteration limits can turn slow convergence into reported errors. The `z == 0` and negative-`z` branches encode singular/domain behavior and should not be casually moved after computations that assume positive `z`.

## Test and Build Signals

Compilation should instantiate `expint(z)`, `expint(z, policy)`, `expint(n, z)`, and `expint(n, z, policy)` across common floating types. Numerical tests should cover `z < 0`, `z == 0`, small positive `z`, interval boundaries for `Ei`, large positive overflow-adjacent values, `n == 0`, `n == 1`, larger `n`, and restricted iteration policies.
