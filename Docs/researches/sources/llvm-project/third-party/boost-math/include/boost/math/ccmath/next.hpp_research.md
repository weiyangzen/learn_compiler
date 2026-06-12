# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/next.hpp

## Purpose
Provides constexpr implementations of `nextafter`, `nexttoward`, and internal adjacent-floating-point helpers. It computes the next representable value toward a direction while preserving standard runtime behavior through `<cmath>`.

## Important APIs/Data Structures
Public APIs include `nextafter`, `nextafterf`, `nextafterl`, `nexttoward`, `nexttowardf`, and `nexttowardl`. Important internals are `float_next`, `float_prior`, radix-specific `float_next_imp`/`float_prior_imp`, `has_hidden_guard_digits`, `normalize_value`, `get_smallest_value`, `get_min_shift_value`, and `exponent_type_t`.

## Control Flow
`nextafter` first handles NaNs, direction equality, and ordering. It then chooses `float_next` or `float_prior`. The helpers classify the input, return NaN/infinity unchanged, preserve overflow boundary behavior, handle zero by returning the smallest signed representable value, and compute one-ulp deltas using `frexp`/`ldexp` for radix-2 or `ilogb`/`scalbn` for other radices. Very small normal values are shifted before stepping to avoid denorm and flush-to-zero issues.

## Dependencies
Uses Boost policies, error handling, assertions, precision/promotion traits, `ilogb`, `ldexp`, `scalbln`, `round`, `fabs`, `fpclassify`, `isfinite`, and `fmod`. It also relies on `boost::math::tools` min/max/digits helpers.

## Integration Points
This is a shared ccmath primitive for algorithms that need deterministic ulp stepping in constexpr contexts. It supports built-in types and backend-style types exposing `backend_type::exponent_type`.

## Risks
Subnormal handling, non-binary radices, hidden guard digits, and backend exponent types are delicate. Runtime behavior may differ from constexpr behavior if platform DAZ/FTZ modes affect standard-library stepping.

## Test/Build Signals
Builds when ccmath is enabled and long-double overloads are conditional. Tests should cover zero direction sign, adjacent values around powers of two, min/denorm boundaries, infinities, NaNs, promoted mixed arguments, and non-default floating backends where available.
