# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/fisher_f.hpp

## Purpose

This header implements the Fisher F distribution for Boost.Math. The distribution is parameterized by two positive degrees of freedom and exposes density, cumulative probability, quantile, complemented probability, and standard moments.

## Important APIs/Data Structures

- `fisher_f_distribution<RealType, Policy>` stores `m_df1` and `m_df2`.
- `typedef fisher_f_distribution<double> fisher_f` is the double-precision alias.
- Accessors are `degrees_of_freedom1()` and `degrees_of_freedom2()`.
- Public functions include `range`, `support`, `pdf`, `cdf`, `quantile`, complemented `cdf` and `quantile`, `mean`, `variance`, `mode`, `skewness`, `kurtosis`, and `kurtosis_excess`.
- C++17 deduction guide promotes constructor arguments with `tools::promote_args`.

## Control Flow

The constructor validates both degrees of freedom with `detail::check_df`. Each operation repeats degree-of-freedom validation and validates `x` or probability arguments as needed.

For `pdf`, negative or non-finite `x` raises a domain error. At `x == 0`, the result depends on `df1`: overflow for `df1 < 2`, `1` for `df1 == 2`, and `0` otherwise. For positive `x`, the implementation differentiates the incomplete-beta CDF and chooses between two algebraically equivalent forms depending on whether `df1 * x > df2`, avoiding incomplete beta arguments too close to one.

`cdf` uses `ibeta` or `ibetac` with the same branch condition. `quantile` uses `ibeta_inv`; complemented quantile uses `ibetac_inv`. Moment functions enforce mathematical existence constraints: mean requires `df2 > 2`, variance `df2 > 4`, mode `df1 > 2`, skewness `df2 > 6`, and kurtosis `df2 > 8`.

## Dependencies

The header depends on Boost.Math config, tuple/promotion tools, `fwd.hpp`, incomplete beta special functions, complement support, common distribution error handling, and `fpclassify.hpp`.

## Integration Points

The distribution plugs into Boost.Math's free-function distribution API and complement framework. It delegates core CDF and inverse-CDF work to the beta special-function implementation. The final include of `derived_accessors.hpp` supplies generic accessors such as median, hazard, cumulative hazard, or standard deviation where not explicitly implemented.

## Risks

Tail accuracy depends heavily on selecting the correct `ibeta`/`ibetac` branch. Several validation checks use compound expressions where `false == check_df(...) && check_df(...)` appears instead of a fully parenthesized conjunction, so malformed second degree-of-freedom cases should be covered. Quantile formulas divide by the beta inverse complement output `y`; endpoint probabilities and extreme parameter values may expose overflow or division sensitivity. Existence constraints for moments are policy errors, not simple `NaN` returns unless the policy says so.

## Test/Build Signals

Compile coverage should instantiate the class with common floating types and call ordinary and complemented CDF/quantile paths. Tests should compare against known F-distribution values, cover `x == 0` special cases, invalid degrees of freedom, invalid `x`, endpoint probabilities, and moment existence thresholds. No build or test command was run for this research report.
