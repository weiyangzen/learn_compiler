# Research: sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/gauss_kronrod.hpp

## Purpose

This header implements Gauss-Kronrod quadrature with embedded Gauss estimates for adaptive integration. It supports non-adaptive evaluation on `[-1, 1]` internally and public adaptive integration over finite, half-infinite, and full-infinite domains.

## Important APIs/Data Structures

- `detail::gauss_kronrod_detail<Real, N, tag>` supplies Kronrod abscissas and weights.
- The generic detail implementation builds abscissas from Legendre zeros plus Legendre-Stieltjes roots and computes Kronrod weights from Legendre and Stieltjes polynomial values.
- Specialized tables are provided for common Kronrod orders including `15`, `21`, `31`, `41`, `51`, and `61`.
- `gauss_kronrod<Real, N, Policy>` exposes `value_type`, inherits the relevant detail table, and uses `gauss<Real, (N - 1) / 2>` for the embedded Gauss estimate.
- `recursive_info<F>` carries the integrand and relative tolerance through recursive subdivision.

## Control Flow

`integrate_non_adaptive_m1_1` evaluates the Kronrod rule and embedded Gauss rule on paired symmetric points. The absolute difference between the two estimates, bounded below by a small epsilon-scaled term, becomes the local error. `recursive_adaptive_integrate` maps a subinterval to `[-1, 1]`, evaluates the non-adaptive rule, compares the local error against relative and propagated absolute tolerances, and bisects until tolerance or `max_levels` stops recursion. The public `integrate` overload applies rational transforms for infinite domains, constructs `recursive_info`, and dispatches to the recursive evaluator.

## Dependencies

The header includes `<array>`, `<vector>`, `<algorithm>`, `boost/math/special_functions/legendre.hpp`, `boost/math/special_functions/legendre_stieltjes.hpp`, and `boost/math/quadrature/gauss.hpp`. It also uses Boost tools for epsilon/root-epsilon and policy domain errors.

## Integration Points

`gauss_kronrod` depends directly on `gauss` table compatibility because every embedded estimate indexes the Gauss weights alongside Kronrod nodes. The adaptive routine is a public integration point for callers needing error estimates (`error`) and L1 diagnostics (`pL1`). The table generation path integrates with Boost's Legendre-Stieltjes special-function implementation when precomputed constants are unavailable.

## Risks

The recursive tolerance logic combines relative and propagated absolute tolerances; edge cases near zero-valued integrals can stop based on local estimates that are hard to reason about. Infinite-domain transforms concentrate difficult behavior near transformed endpoints. Error and L1 accumulation across recursive branches must be kept consistent when refactoring. Since most of the header is numeric tables, accidental constant, ordering, or parity changes would produce plausible but wrong answers.

## Test/Build Signals

Strong signals include polynomial exactness on `[-1, 1]`, adaptive subdivision tests with localized features, finite/reversed/infinite interval tests, and comparisons across specialized and generated tables. Build coverage should instantiate supported orders and extended precision types, and tests should verify that `error` and `pL1` outputs are populated and scaled consistently.
