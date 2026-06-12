# Research: sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/gauss.hpp

## Purpose

This header implements fixed-order Gauss-Legendre quadrature over `[-1, 1]` and transformed finite or infinite intervals. It provides precomputed abscissas and weights for common orders and runtime generation for other supported combinations.

## Important APIs/Data Structures

- `detail::gauss_constant_category<T>` selects the storage strategy for precomputed constants based on precision/category.
- `detail::gauss_detail<Real, N, Category>` supplies `abscissa()` and `weights()` for order `N`.
- Specialized `gauss_detail` tables cover common orders such as `7`, `10`, `15`, `20`, `25`, and `30`, with long-double, quad, and high-precision macro variants.
- The generic `gauss_detail` computes zeros with `boost::math::legendre_p_zeros<Real>(N)` and weights from Legendre polynomial derivatives.
- `gauss<Real, N, Policy>::integrate(f, pL1)` integrates on `[-1, 1]`.
- `gauss<Real, N, Policy>::integrate(f, a, b, pL1)` maps finite, half-infinite, and full-infinite intervals into `[-1, 1]`.

## Control Flow

The core symmetric integration starts at zero for odd `N`, otherwise begins with the first nonzero abscissa. It evaluates paired nodes `x` and `-x`, accumulates weighted function values, and optionally accumulates an L1 estimate from absolute values. The interval overload rejects NaN-like nonsensical domains, then applies one of three rational transforms for `(-infinity, +infinity)`, `[a, +infinity)`, or `(-infinity, b]`. Finite intervals are handled by midpoint/half-width scaling, with equal endpoints returning zero and reversed endpoints recursively negating the result.

## Dependencies

The header uses `<array>` indirectly through table definitions, `<limits>`, `<vector>`, `boost/math/special_functions/legendre.hpp`, and Boost constants. It also relies on Boost policies and numeric helpers visible through the included Boost.Math headers.

## Integration Points

`gauss` is both a public quadrature rule and a support dependency for `gauss_kronrod.hpp`, where the embedded Gauss rule supplies the lower-order estimate. Its table specializations are performance-sensitive integration points because downstream code may instantiate many orders and scalar types. The policy parameter is used for domain errors in the interval overload.

## Risks

Fixed-order Gauss quadrature has no adaptive error estimate beyond optional L1 accumulation, so difficult integrands can silently produce inaccurate results. The infinite-domain transforms can magnify endpoint behavior near `t = +/-1`. Precomputed constant specializations must stay consistent with the generic Legendre formula; table mistakes affect every downstream use. `pL1` is scaled after transformed integrations, so callers relying on L1 for diagnostics need tests around all endpoint classes.

## Test/Build Signals

Relevant signals include exactness tests for polynomials up to the Gauss-Legendre degree, comparison of specialized tables against generic computed weights, interval transform tests for finite/reversed/infinite bounds, and compile tests for extended precision categories. `gauss_kronrod` tests also indirectly exercise these constants.
