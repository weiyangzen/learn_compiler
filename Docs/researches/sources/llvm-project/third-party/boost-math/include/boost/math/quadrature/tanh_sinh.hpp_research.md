# Research: sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/tanh_sinh.hpp

## Purpose

This header exposes tanh-sinh double-exponential quadrature for finite intervals, with additional transforms for infinite endpoints and overloads for endpoint-aware integrands. It is designed for high-accuracy integration of functions with endpoint singularities or strong endpoint behavior.

## Important APIs/Data Structures

- `tanh_sinh<Real, Policy>` stores a shared `detail::tanh_sinh_detail<Real, Policy>`.
- The constructor accepts `max_refinements` and `min_complement`.
- Overloads support `f(x)` and `f(x, complement)` forms over explicit `[a, b]`.
- Canonical overloads integrate over the native transformed interval and also support endpoint-aware callables.
- Optional outputs include `error`, `L1`, and `levels`.

## Control Flow

The `f(x)` bounded overload rejects NaN-like domains, then handles full-infinite, right-infinite, left-infinite, and finite domains. Infinite cases apply rational transforms and scale results/errors/L1 as needed. Finite cases return zero for equal bounds, recurse with sign flip for reversed bounds, compute midpoint and half-width, derive left/right minimum complements to avoid exact endpoint evaluation, and delegate to `tanh_sinh_detail`. The endpoint-aware overload only accepts finite `a < b`, maps negative and positive transformed sides to the corresponding endpoint plus complement, and delegates. Canonical overloads directly call the detail implementation with default complements.

## Dependencies

The header includes `<cmath>`, `<limits>`, `<memory>`, and `boost/math/quadrature/detail/tanh_sinh_detail.hpp`. It uses Boost constants, floating-point helpers such as `float_next`/`float_prior`, policy error handling, and assertion macros through Boost.Math infrastructure.

## Integration Points

This class is the public finite-interval double-exponential integrator used by callers who want Boost.Math quadrature without interacting with detail tables. It is explicitly referenced by `exp_sinh` domain errors as the proper finite-domain algorithm. The endpoint-aware callable contract is an important integration point for functions that can use distance-to-endpoint information to avoid cancellation or singular evaluation.

## Risks

Endpoint complement calculations are sensitive to rounding and contain assertions to catch broken internal logic. The finite transform intentionally avoids exact endpoint evaluation, which can surprise callers expecting `f(a)` or `f(b)` to be sampled. Reversed finite intervals recurse through the same overload and negate results; output error/L1 sign and scaling assumptions should remain tested. Infinite-domain transforms in this header overlap with other quadrature choices, so algorithm selection matters for convergence.

## Test/Build Signals

Tests should cover finite, reversed, equal, half-infinite, and full-infinite bounds; endpoint-singular integrands; both callable signatures; and optional output scaling. Build coverage should instantiate common real types and policy configurations, and assertion-enabled tests should exercise intervals near underflow/minimum complement limits.
