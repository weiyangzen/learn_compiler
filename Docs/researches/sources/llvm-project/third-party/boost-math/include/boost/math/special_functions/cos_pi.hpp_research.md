# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/cos_pi.hpp

## Purpose
This header implements `boost::math::cos_pi`, computing `cos(pi*x)` with argument reduction designed to preserve accuracy at integer and half-integer points. NVRTC builds delegate to device `cospi` intrinsics.

## Important APIs/Data Structures
- Public APIs: `cos_pi(T x, const Policy&)` and `cos_pi(T x)`.
- Detail API: `detail::cos_pi_imp(T x, const Policy&)`.
- NVRTC overloads call `::cospi` and `::cospif`.

## Control Flow
For `|x| < 0.25`, the implementation directly evaluates `cos(pi*x)`. Otherwise it reduces negative values to positive, records whether the integer part is odd to invert the sign, folds the fractional remainder into `[0, 0.5]`, returns exactly zero at `0.5`, and chooses either cosine or sine of a smaller argument before applying the sign. The public wrapper uses a forwarding policy that ignores overflow checks because the result is bounded.

## Dependencies
Normal builds depend on config, `<cmath>`, limits, numeric limits, `math_fwd.hpp`, truncation, promotion, and constants. NVRTC builds only require the device intrinsics available in that compilation mode.

## Integration Points
`bessel.hpp` includes this header for Bessel algorithms that need accurate trigonometric multiples of pi. Public APIs follow Boost.Math promotion and policy narrowing conventions.

## Risks
Argument reduction for very large `x` is limited by the precision of `floor` and the input type; once fractional bits are unavailable, exact half-integer behavior cannot be recovered. Exact comparison `rem == 0.5f` depends on representation after reduction. NVRTC behavior may differ from the custom reduction path.

## Test/Build Signals
Tests should cover integers, half-integers, quarters, negative inputs, small direct-path inputs, very large inputs, float/double/long double, policy overload compilation, and NVRTC-specific overload compilation when available.
