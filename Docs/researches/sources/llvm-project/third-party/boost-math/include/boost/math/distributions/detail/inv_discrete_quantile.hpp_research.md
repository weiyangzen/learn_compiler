# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/detail/inv_discrete_quantile.hpp

## Purpose
This detail header provides generic inverse quantile machinery for discrete distributions. It brackets and solves a CDF root, then rounds according to the distribution policy’s discrete quantile mode.

## Important APIs/Data Structures
`distribution_quantile_finder<Dist>` evaluates either `cdf(dist, x) - target` or `target - cdf(complement(dist, x))`. `do_inverse_discrete_quantile` performs bracketing and TOMS748 solving. Public overloads of `inverse_discrete_quantile` handle policy modes: real, integer round outwards, inwards, down, up, and nearest.

Rounding helpers include `adjust_bounds`, `round_to_floor`, and `round_to_ceil`. These use floating-point predecessor/successor logic to find exact CDF roots across plateaus.

## Control Flow
The main solver clamps the guess to distribution support, evaluates the CDF residual, optionally performs linear search for small guesses, tries additive bracketing, then multiplicative bracketing. Once a sign-changing bracket is found, it adjusts bounds for integer rounding tolerance and calls `toms748_solve`.

Each public policy overload pre-handles probabilities at or below `pdf(dist, 0)`, chooses a tolerance and adjusted initial guess, calls the solver, and applies floor/ceil/nearest rounding semantics.

## Dependencies
The header depends on Boost.Math config, integer types, precision helpers, TOMS748 root solving, tuple support, distribution `support`, `pdf`, `cdf`, `complement`, floating-point next/prior helpers, and policy iteration/rounding types.

## Integration Points
Discrete distributions such as binomial use this shared helper for quantile implementations. It centralizes policy-visible rounding behavior across multiple distributions.

## Risks
The solver assumes monotone CDF behavior and valid support bounds. It also repeatedly evaluates PDF/CDF, so distributions with expensive CDFs can have costly quantiles. Plateau handling is subtle and directly affects exact integer quantile behavior near jumps and tail probabilities.

## Test/Build Signals
Tests should cover all rounding policies, small guesses using linear search, additive and multiplicative bracketing paths, support-bound clamping, complement quantiles, and iteration-limit failures. Cross-distribution tests should verify consistent rounding semantics.
