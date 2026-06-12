# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/legendre_stieltjes.hpp

## Purpose

This header implements `boost::math::legendre_stieltjes<Real>`, a small class for constructing and evaluating Legendre-Stieltjes polynomials of order `m > 0`. The file documents the quadrature motivation directly: these polynomials are used to extend Gaussian quadratures, commonly as Gauss-Kronrod quadratures, following Patterson's formulation.

## Important APIs/Data Structures

- `legendre_stieltjes(size_t m)` builds the coefficient vector for the polynomial in a Legendre-polynomial basis. It rejects `m == 0` with `std::domain_error`.
- `Real norm_sq() const` returns the squared norm of the constructed polynomial using parity-specific denominators.
- `Real operator()(Real x) const` evaluates the polynomial at `x` by iterating Legendre recurrences.
- `Real prime(Real x) const` evaluates the derivative by summing derivatives of the Legendre basis terms.
- `std::vector<Real> zeros() const` computes positive zeros, with an explicit zero for odd order.
- Private state is `std::vector<Real> m_a`, storing one-based expansion coefficients with element zero set to quiet NaN as a guard, and `int m_m`, the order.

## Control Flow

Construction maps order `m` to Patterson's `n = m - 1`, computes parity parameters `q` and `r`, allocates coefficients, seeds the final coefficient to one, then fills lower coefficients with nested loops using Patterson equation 12's ratio recurrence. Evaluation starts with `P_0 = 1` and `P_1 = x`, chooses the first term based on odd/even order, and advances two Legendre degrees per coefficient via `legendre_next`.

`zeros()` first asks Boost Legendre support for `legendre_p_zeros<Real>(m_m - 1)`. It uses the interlacing intervals between those zeros and `1`, tightens each bracket with `boost::math::tools::bisect`, then refines with `newton_raphson_iterate` using `operator()` and `prime()`. Debug assertions check the refined root stays inside the bracket.

## Dependencies

The header includes `<iostream>`, `<vector>`, `boost/math/tools/roots.hpp`, and `boost/math/special_functions/legendre.hpp`. It depends on Legendre polynomial evaluation, derivative internals through `detail::legendre_p_prime_imp`, Legendre zeros, constants, root-finding tools, numeric limits, and Boost assertion/policy facilities made available by included Boost headers.

## Integration Points

This class integrates with Boost.Math's Legendre special functions rather than exposing a standalone C API. Consumers can construct a polynomial object, evaluate it as a function object, ask for derivatives, and use its zeros in quadrature rule construction. It is header-only and templated on `Real`, so it participates in normal Boost.Math type-generic usage.

## Risks

The implementation assumes the Patterson coefficient recurrence is numerically stable enough for the requested order and `Real` type. Zero finding relies on interlacing and on Newton refinement after bisection; failures in bracketing or derivative quality can surface as assertions or poor convergence. The use of `std::ptrdiff_t` intermediate products in the coefficient recurrence may be sensitive to very large `m`. The explicit use of `detail::legendre_p_prime_imp` couples this header to an internal implementation symbol.

## Test/Build Signals

Useful checks include compiling a translation unit that includes this header alone, constructing several small orders, checking parity behavior, confirming `operator()(zero)` is near zero for `zeros()`, and comparing norms/evaluations with known Patterson or Gauss-Kronrod reference values. Build signals should include template instantiation for `float`, `double`, `long double`, and any multiprecision type supported by the surrounding Boost.Math build.
