# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/skew_normal.hpp

## Purpose

This header implements Boost.Math's skew normal distribution. It extends the normal distribution with a finite shape parameter while preserving the usual location and scale parameters. The file provides density, distribution, quantile, complement, moment, mode, and accessor APIs for `skew_normal_distribution<RealType, Policy>`.

## Important APIs and Data Structures

- `skew_normal_distribution<RealType, Policy>` stores `location_`, `scale_`, and `shape_`.
- `skew_normal` is the `double` convenience typedef.
- Public accessors are `location()`, `scale()`, and `shape()`, with matching free functions.
- Distribution APIs include `range`, `support`, `pdf`, `cdf`, complemented `cdf`, `quantile`, complemented `quantile`, `mean`, `variance`, `mode`, `skewness`, `kurtosis`, and `kurtosis_excess`.
- `detail::check_skew_normal_shape` validates that shape is finite.
- `detail::skew_normal_mode_functor` supplies a function/derivative pair for Newton-Raphson mode solving.
- `detail::mode_fallback` provides an alternate mode search through `generic_find_mode_01`.

## Control Flow

Construction validates scale, location, and shape. The `pdf` path validates parameters and `x`, handles infinite `x` as zero density, standardizes `x` as `(x - location) / scale`, and evaluates `2 * normal_pdf(z) * normal_cdf(shape * z) / scale`.

The `cdf` path validates inputs, handles infinities explicitly, standardizes `x`, and evaluates the skew-normal CDF with the standard normal CDF minus twice Owen's T function. The complemented CDF mirrors this with normal complement plus twice Owen's T.

The `mode` path handles zero shape as the location and negative shape by solving the positive-shape distribution and reflecting the result. For positive shape, it interpolates an initial guess from static shape/guess tables, then runs `tools::newton_raphson_iterate` over a bounded interval. If root iteration exhausts the policy limit, it raises an evaluation error.

The `quantile` path validates inputs, starts from a normal quantile using `erfc_inv`, adjusts the guess with a Cornish-Fisher expansion based on skewness and excess kurtosis, then refines by bracketing and solving `cdf(x) - p`. It performs a final Newton step when possible. Complement quantiles are reduced by constructing a reflected distribution with negated location and shape and negating the result.

## Dependencies

The file depends on Boost.Math normal distribution support, Owen's T function, complement wrappers, common error handling, constants, tuple utilities, root solvers, assertions, generic mode finding, and `derived_accessors.hpp`. It also uses standard `<utility>` and `<algorithm>` for range pairs and interpolation table lookup.

## Integration Points

This is a standard Boost.Math distribution header with `value_type` and `policy_type`, deduction guides, complement overloads, and free-function distribution APIs in `boost::math`. It integrates with `normal_distribution` for PDF/CDF/quantile seeds, `owens_t` for skew-normal CDF evaluation, `tools::bracket_and_solve_root` for quantile inversion, and `tools::newton_raphson_iterate` for mode estimation. The end-of-file include of `derived_accessors.hpp` makes generic derived accessors available after the distribution-specific functions are declared.

## Risks

`quantile` and `mode` are iterative and can raise evaluation errors if policy iteration limits are too low or if numeric bracketing performs poorly for extreme shape/probability combinations. The `mode` implementation relies on fixed interpolation tables and hard-coded search bounds for positive shape. Shape must be finite but can be very large, which stresses the Owen's T path, mode approximation, and root solving. Generic code should expect behavior to depend on the configured policy for domain and evaluation errors.

## Test/Build Signals

Useful tests should cover the `shape == 0` reduction to the normal distribution, positive and negative shape symmetry, infinities in `pdf` and `cdf`, complement consistency, moment formulas, and quantile round-trips through `cdf(quantile(p))`. Mode tests should include zero, small positive, large positive, and negative shape values because that path combines table interpolation, reflection, and Newton iteration. Build coverage should verify deduction guides and the `derived_accessors.hpp` integration.
