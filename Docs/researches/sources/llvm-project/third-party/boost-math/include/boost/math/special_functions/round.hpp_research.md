# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/round.hpp

## Purpose
`round.hpp` implements Boost.Math rounding-to-nearest-away-from-zero style helpers and integer-returning rounding conversions with Boost policy error handling. It also provides reduced CUDA NVRTC overloads that delegate to device math functions.

## Important APIs/Data Structures
- `boost::math::round(v, pol)` and `round(v)` return the promoted rounded value.
- `iround`, `lround`, and `llround` return `int`, `long`, and `long long`.
- `detail::round(v, pol, std::false_type)` handles non-integer-like values; `std::true_type` returns integer-like inputs unchanged.
- `detail::is_integer_for_rounding<T>` from `math_fwd.hpp` chooses the dispatch path.

## Control Flow
For non-integer-like inputs, `round` rejects non-finite values with `raise_rounding_error`. Values between `-0.5` and `0.5` return zero. Positive values compute `ceil(v)` and compare `ceil(v)-v`; negative values compute `floor(v)` and compare `v-floor(v)`, avoiding edge rounding traps near large integral values. Integer conversion functions first call `round`, then compare the result against `2^digits` for the target integer type before casting.

## Dependencies
The header depends on Boost.Math config, policy error handling, forward declarations, fp classification, type promotion, standard `<type_traits>`, `<limits>`, and `<cmath>`. When ccmath constexpr support is available, it uses `boost::math::ccmath::ldexp` for compile-time integer bounds.

## Integration Points
The APIs live in `boost::math` and follow Boost.Math policy behavior for non-finite and out-of-range conversion cases. GPU/NVRTC builds skip the full implementation and map to `::round`, `::roundf`, `::lround`, `::lroundf`, `::llround`, and `::llroundf`.

## Risks
Rounding tie behavior and integer overflow behavior are policy-sensitive and must match Boost.Math expectations rather than necessarily matching every C library overload. User-defined numeric types require implicit conversion to integer targets for `iround`/`lround`/`llround`, or custom overloads through ADL. GPU/NVRTC behavior is less policy-rich than the host implementation.

## Test/Build Signals
Useful tests include half-integers, direct predecessors/successors of `0.5` and `-0.5`, large exactly integral floating values, non-finite inputs, and conversion bounds for each integer target. Builds should exercise constexpr-ldexp and fallback paths, plus NVRTC-specific overload compilation when relevant.
