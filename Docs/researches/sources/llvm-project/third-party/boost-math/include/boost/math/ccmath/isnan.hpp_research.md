# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/isnan.hpp

## Purpose
This header provides constexpr-capable NaN classification through `boost::math::ccmath::isnan`.

## Important APIs/Data Structures
The public API is templated `isnan(T)`, guarded against macro substitution.

## Control Flow
In constant evaluation, it uses the standard NaN property `x != x`. Runtime calls delegate to `boost::math::isnan`, casting integral inputs to `double`.

## Dependencies
It depends on `boost/math/special_functions/fpclassify.hpp` and `ccmath/detail/config.hpp`.

## Integration Points
It is one of the most widely used ccmath helpers, feeding `abs`, `isfinite`, comparisons, `fpclassify`, and arithmetic special-case logic.

## Risks
The `x != x` test assumes IEEE-like NaN behavior and can be affected by unusual numeric types or aggressive compiler assumptions. Integral casts are harmless but rely on runtime Boost.Math classification.

## Test/Build Signals
Signals include constexpr NaN and non-NaN checks for float/double/long double, integral values, and runtime parity with Boost.Math `isnan`.
