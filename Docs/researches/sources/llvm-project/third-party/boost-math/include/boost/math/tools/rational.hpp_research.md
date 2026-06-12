# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/rational.hpp

## Purpose
This header provides Boost.Math's low-level polynomial and rational-function evaluators. It supports runtime-sized coefficient arrays, compile-time-sized C arrays, and `std::array` inputs when NVRTC is not active. It also conditionally includes unrolled Horner implementation headers selected by `BOOST_MATH_POLY_METHOD`, `BOOST_MATH_RATIONAL_METHOD`, and `BOOST_MATH_MAX_POLY_ORDER`.

## Important APIs/data structures
- `evaluate_polynomial(const T* poly, U const& z, size_t count)` evaluates coefficients in ascending power order with Horner's rule.
- `evaluate_polynomial(const T(&)[N], const V&)` and `evaluate_polynomial(const std::array<T,N>&, const V&)` dispatch through `detail::evaluate_polynomial_c_imp` to compile-time specializations.
- `evaluate_even_polynomial` evaluates `P(z*z)`.
- `evaluate_odd_polynomial` evaluates `a0 + z * P_tail(z*z)`.
- `evaluate_rational` evaluates numerator and denominator arrays of equal length and divides the two results.

## Control flow
Runtime polynomial evaluation asserts `count > 0`, starts from the highest-order coefficient, then walks backward multiplying by `z` and adding the next coefficient. Compile-time overloads build an `integral_constant` tag and forward to generated/unrolled detail implementations. Rational evaluation chooses two traversal strategies: normal Horner order for `z <= 1`, and reciprocal traversal for `z > 1`, reducing overflow risk for large arguments.

## Dependencies
The header depends on Boost.Math configuration, assertions, type traits, integer typedefs, and optional `std::array`. It includes generated detail headers through preprocessor token joining, so build behavior depends on Boost.Math configuration macros. GPU support is expressed through `BOOST_MATH_GPU_ENABLED` and `BOOST_MATH_NOEXCEPT`.

## Integration points
These evaluators are shared infrastructure for special-function approximations, Lanczos approximations, and coefficient-table code across Boost.Math. The generated Horner headers are integration points for performance-tuned unrolled evaluation. The `std::array` overloads are disabled under `BOOST_MATH_HAS_NVRTC`.

## Risks
Callers must pass non-empty arrays and matching numerator/denominator lengths; only the polynomial runtime path asserts the count. `evaluate_odd_polynomial` assumes at least one coefficient and calls the tail evaluator with `count - 1`, so an invalid count can underflow. Rational evaluation can still divide by zero if the denominator approximation evaluates to zero. Macro-selected generated headers can hide build failures if configuration values do not match available generated files.

## Test/build signals
Useful signals include compiling consumers under each supported `BOOST_MATH_POLY_METHOD` and `BOOST_MATH_RATIONAL_METHOD`, testing runtime and compile-time overload parity, checking GPU/NVRTC builds where `std::array` is excluded, and numerical tests for large `z` rational approximations where reciprocal traversal is intended to avoid overflow.
