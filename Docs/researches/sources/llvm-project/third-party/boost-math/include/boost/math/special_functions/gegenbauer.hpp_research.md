# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/gegenbauer.hpp

## Purpose
This header implements Gegenbauer polynomials and their derivatives through recurrence formulas for floating-point real types.

## Important APIs/Data Structures
- `gegenbauer<Real>(unsigned n, Real lambda, Real x)` evaluates `C_n^lambda(x)`.
- `gegenbauer_derivative<Real>(unsigned n, Real lambda, Real x, unsigned k)` evaluates the kth derivative.
- `gegenbauer_prime<Real>(unsigned n, Real lambda, Real x)` is the first-derivative convenience wrapper.

## Control Flow
The polynomial function rejects integral `Real` at compile time and validates `lambda > -1/2`, throwing `std::domain_error` when exceptions are enabled or returning quiet NaN otherwise. It returns `1` for `n == 0`, seeds `y0 = 1` and `y1 = 2 * lambda * x`, then iterates the three-term recurrence until `k` reaches a floating epsilon-adjusted `n`. Derivatives return zero when `k > n`; otherwise they evaluate a lower-degree Gegenbauer polynomial with shifted `lambda + k` and multiply by the product of `2 * lambda`, `2 * (lambda + 1)`, and so on.

## Dependencies
The file uses Boost config, type traits, and numeric limits. It conditionally includes `<stdexcept>` when exceptions are enabled.

## Integration Points
The functions live in `boost::math` and are GPU-enabled. They are independent of Boost.Math policy types, unlike many older special-function headers, so callers get direct exception-or-NaN behavior for invalid `lambda`.

## Risks
The recurrence can be unstable for high degree or difficult `x`/`lambda` regions. The implementation comments mention a possible symmetry optimization for `x < 0` that is disabled. There is no policy-based overflow or convergence handling.

## Test/Build Signals
Tests should cover `n = 0`, `n = 1`, recurrence identities, derivative identities, `k > n`, invalid `lambda`, exception-disabled behavior, and GPU compilation when relevant.
