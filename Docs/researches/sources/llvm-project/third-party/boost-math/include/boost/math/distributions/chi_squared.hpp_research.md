# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/chi_squared.hpp

## Purpose
This header implements the chi-squared distribution with positive degrees of freedom. It provides density, distribution, inverse distribution, complements, statistics, and a root-finding helper for required degrees of freedom.

## Important APIs/Data Structures
- `chi_squared_distribution<RealType, Policy>` stores `m_df`.
- `chi_squared` is a `double` alias.
- Static `find_degrees_of_freedom` solves for degrees of freedom using a nested estimator.
- `detail::df_estimator<RealType, Policy>` evaluates the root objective for parameter estimation.

## Control Flow
Construction validates degrees of freedom with `detail::check_df`. `pdf` rejects negative or non-finite `chi_square`, handles `x == 0` depending on degrees of freedom, then calls `gamma_p_derivative(df / 2, x / 2) / 2`. `cdf` and complement call `gamma_p` and `gamma_q`; quantiles call `gamma_p_inv` and `gamma_q_inv`. `find_degrees_of_freedom` brackets and solves a root using `tools::bracket_and_solve_root`.

## Dependencies
The header depends on Boost numeric limits, TOMS748/root utilities, gamma special functions, complement wrappers, common error handling, floating-point classification, and policies.

## Integration Points
It maps chi-squared distribution operations onto gamma functions and integrates with the Boost complement wrapper. The root-finding estimator calls this distribution's own `cdf` and `quantile`, so it is sensitive to policy and numeric changes in those functions.

## Risks
The probability validation in `find_degrees_of_freedom` uses a combined boolean expression that should be preserved or reviewed carefully if refactored. Mode is undefined for degrees of freedom below two. PDF at zero can overflow for degrees of freedom less than two.

## Test/Build Signals
Tests should cover `df` validation, PDF at zero for `df < 2`, `df == 2`, and `df > 2`, gamma-based CDF/quantile round trips, complement behavior, statistics, mode errors, and convergence/failure paths of `find_degrees_of_freedom`.
