# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/sin_pi.hpp

## Purpose
`sin_pi.hpp` computes `sin(pi * x)` more accurately than a direct multiply-and-sin for many arguments, especially near integer and half-integer values.

## Important APIs/Data Structures
- `boost::math::sin_pi(x, pol)` returns the promoted result under a forwarding policy.
- `boost::math::sin_pi(x)` uses the default policy.
- `detail::sin_pi_imp` handles nonnegative core argument reduction.
- `detail::sin_pi_dispatch` handles negative input symmetry.

## Control Flow
Negative inputs are reflected with odd symmetry. For small positive `x < 0.5`, the implementation computes `sin(pi*x)` directly. Otherwise it determines integer parity from `floor(x)`, adjusts the sign, reduces to the fractional distance from the nearest integer or half-integer, returns exact `+1` or `-1` for `rem == 0.5`, and computes `sin(pi*rem)` for the reduced argument.

## Dependencies
The host implementation depends on Boost.Math config, numeric limits, truncation support, promotion, constants, and standard math functions. It normalizes policy options to avoid float/double promotion and ignore overflow errors because the mathematical result is bounded by `[-1, 1]`.

## Integration Points
`sin_pi` is used by other special functions that need stable reflection formulas, including `trigamma.hpp`. NVRTC builds map to CUDA `::sinpi` and `::sinpif`.

## Risks
Very large inputs can lose fractional information before reduction because the input type may not represent all integer/fractional bits. The parity check depends on floating arithmetic around `floor(rem/2)*2`. Exact half-integer detection is type-sensitive. GPU behavior follows platform `sinpi` implementations rather than the host reduction code.

## Test/Build Signals
Test integer, half-integer, negative, small-magnitude, and large-magnitude arguments; compare against direct `sin(pi*x)` only where that is reliable. Reflection-formula users should test near poles where small sign or reduction errors are amplified. Build signals include host and NVRTC configurations.
