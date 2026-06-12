# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/inverse_chi_squared.hpp

## Purpose

This header defines Boost.Math's scaled inverse chi-squared distribution. It models a positive continuous random variable parameterized by degrees of freedom and scale, and exposes density, distribution, inverse distribution, complement handling, range/support, and moments through the standard Boost.Math distribution API.

## Important APIs/Data Structures

- `detail::check_inverse_chi_squared()` combines `check_scale()` and `check_df()` validation.
- `template <class RealType = double, class Policy = policies::policy<> > class inverse_chi_squared_distribution` stores `m_df` and `m_scale`.
- Constructors support `(df, scale)` and a default-scale form where `scale = 1 / df`.
- Accessors `degrees_of_freedom()` and `scale()` expose the parameters.
- Free functions implement `range`, `support`, `pdf`, `cdf`, complemented `cdf`, `quantile`, complemented `quantile`, `mean`, `variance`, `mode`, `skewness`, `kurtosis`, and `kurtosis_excess`.
- Deduction guides promote constructor argument types through `boost::math::tools::promote_args` when available.

## Control Flow

Construction stores parameters and validates degrees of freedom and scale using Boost policy-aware checks. The default-scale constructor validates only the degrees of freedom after computing `1 / df`.

`pdf`, `cdf`, and quantile logic use the relationship to the inverse gamma distribution with shape `df / 2` and scale `df * scale / 2`. `pdf` validates the distribution and `x`, returns zero at `x == 0`, computes `df * scale / (2 * x)`, and uses `gamma_p_derivative()` with an additional Jacobian factor. `cdf` returns `gamma_q(df / 2, (df * scale / 2) / x)`, while complemented `cdf` returns the corresponding `gamma_p()` value. Quantiles invert those gamma tails with `gamma_q_inv()` or `gamma_p_inv()` and divide the inverse-gamma scale by the result, raising overflow if the gamma inverse is zero.

The summary-statistic functions apply closed forms with explicit domain checks: mean requires `df > 2`, variance requires `df > 4`, skewness requires `df > 6`, and kurtosis requires `df > 8`.

## Dependencies

The header uses Boost.Math configuration and tuple helpers, distribution forwarding and complement support, policy-based common error handling, `boost::math::isfinite`, and gamma special functions including `gamma_p`, `gamma_q`, `gamma_p_derivative`, `gamma_p_inv`, and `gamma_q_inv`.

## Integration Points

The distribution participates in Boost.Math's generic distribution interface via free functions and the `inverse_chi_squared` typedef. Complement support is wired through `complement.hpp` and `complemented2_type`, and the final `derived_accessors.hpp` include enables generic derived accessors such as median after all distribution-specific functions are declared.

## Risks

- The main `quantile()` validation contains an unusual combined condition using `&&` after a failed `check_df()`, followed by a separate probability check. It is likely harmless for normal valid inputs but is a maintenance hotspot for policy error semantics.
- The default constructor form computes `m_scale = 1 / m_df` before checking `df`; invalid or zero `df` may produce floating-point side effects before policy handling.
- The two-parameter constructor validates `df` and `scale` with `&&`; depending on policy behavior, a failing `df` check may skip scale validation.
- Tail quantiles can overflow when the gamma inverse approaches zero, and the code explicitly maps that to Boost policy overflow handling.

## Test/Build Signals

This header is template-only and should build wherever Boost.Math distribution headers are instantiated. Tests should cover both constructors, invalid degrees of freedom and scale under policy variants, `x == 0`, negative and infinite `x`, ordinary and complemented CDFs, both quantile directions near `p == 0` and `p == 1`, and moment domain boundaries at `df` values 2, 4, 6, and 8.
