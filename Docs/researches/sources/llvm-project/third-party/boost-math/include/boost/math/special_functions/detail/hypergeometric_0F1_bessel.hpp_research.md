# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_0F1_bessel.hpp

## Purpose
This header evaluates `0F1(; b; z)` for negative `z` using its Bessel-J representation. It is a specialized path intended for a call site that has already determined `z < 0`.

## Important APIs/Data Structures
The single API is `detail::hypergeometric_0F1_bessel<T, Policy>(b, z, pol)`. It computes `sqrt(-z)`, evaluates `cyl_bessel_j(b - 1, 2 * sqrt(-z))`, and multiplies by `Gamma(b) / sqrt(-z)^(b-1)`. For large `b`, it switches from direct `tgamma` and `pow` to logarithmic `lgamma` scaling.

## Control Flow
The function asserts `z < 0`, computes the Bessel multiplier, then chooses between two prefix strategies. If `b > max_factorial<T>::value`, the prefix is formed as `exp(lgamma(b) - (b - 1) * log(sqrt_z))`; otherwise it uses `tgamma(b) / pow(sqrt_z, b - 1)` directly. The return value is prefix times the Bessel result.

## Dependencies
It includes `boost/math/special_functions/bessel.hpp` and `boost/math/special_functions/gamma.hpp`; it also relies on Boost.Math constants/tools exposed by those headers.

## Integration Points
This is a domain-specific helper for the broader hypergeometric implementation. It should be reached only after the top-level dispatcher validates denominator parameters and chooses the negative-argument Bessel representation.

## Risks
The assertion is not a runtime domain guard in release builds, so an incorrect caller can compute `sqrt(-z)` for nonnegative input. Large `b` values still risk overflow or underflow in the exponential prefix. Accuracy depends on Bessel-J behavior for large order and argument.

## Test/Build Signals
Compare against direct `0F1` series for small negative `z`, high-precision references for large `b`, and boundary cases around `max_factorial<T>::value`. Tests should include release builds where the assert is inactive to ensure callers enforce the precondition.
