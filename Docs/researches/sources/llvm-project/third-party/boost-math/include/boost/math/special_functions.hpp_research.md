# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions.hpp

## Purpose

This header is an umbrella include for Boost.Math special functions. It exists so users can include one header instead of selecting individual special-function headers.

## Important APIs/Data Structures

- The file defines no new functions or classes directly.
- It includes a broad collection of special-function headers: Airy, inverse hyperbolics, Bernoulli, Bessel, beta, binomial, cube root, trigonometric helpers, Chebyshev, digamma, elliptic integrals, error functions, exponential integrals, factorials, floating-point classification, gamma, orthogonal polynomials, hypergeometric functions, Lanczos, rounding/modf/truncation, Lambert W, Gegenbauer, Jacobi, and others.
- `legendre_stieltjes.hpp` is included only when `BOOST_MATH_NO_EXCEPTIONS` is not defined.

## Control Flow

There is no runtime control flow. The preprocessor include guard prevents repeated inclusion, and one conditional include controls exception-dependent Legendre-Stieltjes availability.

## Dependencies

The header depends entirely on the transitive dependencies of all included Boost.Math special-function headers. It intentionally pulls in many independent modules and therefore has broad compile-time and macro-configuration impact.

## Integration Points

This is a convenience integration point for users and downstream headers that want the complete special-function surface. It also affects build systems and precompiled headers because it expands to many headers. The conditional Legendre-Stieltjes include matters to quadrature code such as Gauss-Kronrod table generation when exception support is available.

## Risks

Umbrella inclusion can increase compile times, expose macro/configuration interactions, and hide the minimal dependency set needed by a translation unit. The file includes `next.hpp` and `owens_t.hpp` twice, which is harmless under include guards but still worth noting for include hygiene. Exception-disabled builds omit Legendre-Stieltjes from this umbrella even though direct includes may still be expected elsewhere.

## Test/Build Signals

Primary signals are compile tests for the umbrella under default, no-exception, and representative platform configurations. Include-what-you-use or dependency-size checks can detect accidental growth. Smoke tests should verify that representative functions from the included families are visible after including this header alone.
