# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/next.hpp

## Purpose

This header implements Boost.Math utilities for navigating discrete floating-point representations: next representable value, prior representable value, `nextafter`, distance in ULP steps, and advancing by an integer number of representable steps.

## Important APIs/Data Structures

- `float_next(val, policy)` returns the next representable value toward positive infinity.
- `float_prior(val, policy)` returns the previous representable value toward negative infinity.
- `nextafter(val, direction, policy)` chooses `float_next`, identity, or `float_prior` based on comparison with `direction`.
- `float_distance(a, b, policy)` returns the signed number of representable steps from `a` to `b`.
- `float_advance(val, int distance, policy)` advances by a signed step count.
- Internal helpers include `has_hidden_guard_digits`, `normalize_value`, `get_smallest_value`, `has_denorm_now`, `get_min_shift_value`, and `exponent_type`.

## Control Flow

The implementation is disabled under `BOOST_MATH_HAS_NVRTC`; otherwise it selects radix-2 or non-radix-2 algorithms using `std::numeric_limits`. `float_next_imp` and `float_prior_imp` classify inputs, handle infinities and NaNs through policy errors or boundary returns, reject overflow beyond max finite values, return the smallest representable value around zero, and compute one ULP with `frexp`/`ldexp` or `ilogb`/`scalbn`. Special branches shift tiny values before recursion to avoid denormal-related problems on Intel SSE2 FTZ/DAZ modes.

`float_distance_imp` normalizes ordering and signs recursively, handles zero-crossing with explicit smallest-value offsets, splits intervals when ULP size changes across exponent boundaries, and uses compensated subtraction to compute an integer distance. `float_advance_imp` handles trivial distances, delegates tiny values to repeated next/prior calls, then walks exponent boundaries using `float_distance` before applying the final scaled step.

## Dependencies

The header uses Boost config, `math_fwd.hpp`, policy error handling, floating classification, sign, truncation, tools traits, `<type_traits>`, and `<cfloat>`. When SSE2 support is detected it includes `xmmintrin.h` and checks MXCSR flags to decide whether denormals are effectively flushed.

## Integration Points

`math_fwd.hpp` declares these APIs and policy macro wrappers. Other Boost.Math headers use these primitives for numerically sensitive stepping; the broader special-functions tree references `float_next` and `float_distance` in places such as hypergeometric and Lambert W code. The functions return promoted argument types, so they integrate with Boost.Math's template promotion model.

## Risks

This code is highly sensitive to platform floating-point behavior, denormal handling, numeric_limits accuracy, radix, and hidden guard digits in decimal types. Several paths are recursive for sign, zero, and denormal handling. Policy error paths cover NaNs, overflow, and internal evaluation failures, but non-IEEE FPU modes can still create difficult behavior. The file comments include a TODO to remove recursion from these algorithms.

## Test/Build Signals

Tests should cover zero, signed zero, min normal, denorm min, max finite, positive/negative infinities, NaNs, powers of two, values near exponent boundaries, decimal-radix types, integral/floating mixed `float_distance`, and SSE2 FTZ/DAZ configurations where possible. Build signals should include regular CPU builds, no-NVRTC exclusion behavior, and policy customization for domain/overflow/evaluation errors.
