# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/polynomial_gcd.hpp

## Purpose

This header implements greatest-common-divisor support for `boost::math::tools::polynomial<T>`, including content/primitive-part helpers and algorithms for integer and floating coefficient domains.

## Important APIs and Data Structures

- `content(polynomial<T> const&)` returns the coefficient GCD.
- `primitive_part(polynomial<T> const&, T const&)` and `primitive_part(polynomial<T> const&)`.
- `leading_coefficient(polynomial<T> const&)`.
- `subresultant_gcd(polynomial<T> u, polynomial<T> v)` for integer coefficients.
- Overloaded `gcd(polynomial<T> const&, polynomial<T> const&)` selected by coefficient traits.
- Standalone fallback definitions for `boost::integer::gcd_range` and Euclidean GCD.

## Control Flow

For integral polynomials, `subresultant_gcd` handles zero inputs, orders the operands by degree, reduces both to primitive parts, then loops through pseudo-division remainders while adjusting by Knuth's content-control factors. Floating polynomials dispatch to a Euclidean algorithm. Bounded integer coefficient GCD is intentionally rejected with a static assertion.

## Dependencies

The header includes algorithm/type-trait support, `is_standalone.hpp`, and `polynomial.hpp`. Full Boost builds use `<boost/integer/common_factor_rt.hpp>`; standalone builds provide local GCD helpers.

## Integration Points

It extends Boost integer GCD dispatch for polynomial types and brings `boost::math::tools::gcd` into `boost` and `boost::integer` namespaces for overload discovery.

## Risks

Subresultant intermediates can grow dramatically, so bounded integer coefficients are disallowed. Floating GCD is numerically sensitive to near-common factors and exact zero tests. Content reduction assumes coefficient GCD behavior is valid for `T`.

## Test and Build Signals

Tests should cover zero inputs, equal polynomials, relatively prime polynomials, shared polynomial factors, unbounded integer coefficients, static rejection for bounded integers, and floating Euclidean behavior. Build signals include standalone and full Boost configurations.
