# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/rsqrt.hpp

## Purpose
`rsqrt.hpp` computes reciprocal square root, `1 / sqrt(x)`, with a simple fast path for built-in non-integral arithmetic types and a Newton refinement path for other real-like numeric types.

## Important APIs/Data Structures
- `boost::math::rsqrt<Real>(Real const& x)` is the only public API.
- The function uses `if constexpr` to distinguish built-in floating arithmetic from integral or user-defined real types.
- Newton iteration uses `x1 = x0 + x0 * (1 - x * x0 * x0) / 2`.

## Control Flow
For arithmetic non-integral `Real`, the function directly returns `1 / sqrt(x)`. Otherwise it checks whether `x` is outside the range representable by `long double`; if so, it also returns direct `1 / sqrt(x)`. For in-range non-fast-path values, it seeds from a `long double` reciprocal square root, iterates until changes are within a tolerance based on `sqrt(epsilon<Real>()) * x0 / 512`, then performs one final Newton step.

## Dependencies
The header uses `<cmath>`, `<type_traits>`, `<limits>`, and Boost.Math standalone/config detection. Outside standalone mode it requires C++17 `if constexpr` support and errors if that is not available.

## Integration Points
This is a header-only function in `boost::math` and relies on unqualified `sqrt` to support ADL for user-defined numeric types. It is independent of Boost.Math policy error handling.

## Risks
The function does not explicitly validate negative, zero, NaN, or infinity inputs; it delegates those semantics to `sqrt` and division. For user-defined types, `std::numeric_limits<Real>::epsilon()` and comparisons against `long double` bounds must be meaningful. The convergence threshold assumes a floating-like `Real` with sane arithmetic and `abs` availability.

## Test/Build Signals
Tests should cover ordinary positive floating values, integral arguments, multiprecision or custom real-like types, very small and very large values, zero, negative inputs, and NaN/infinity propagation. C++17 configuration is a build requirement outside standalone mode.
