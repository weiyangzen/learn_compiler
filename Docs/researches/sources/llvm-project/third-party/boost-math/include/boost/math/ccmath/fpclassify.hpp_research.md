# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/fpclassify.hpp

## Purpose
This header provides a constexpr-capable `fpclassify` in `boost::math::ccmath`.

## Important APIs/Data Structures
It defines floating and integral overloads of `fpclassify`, using standard classification constants such as `FP_NAN`, `FP_INFINITE`, `FP_ZERO`, `FP_SUBNORMAL`, and `FP_NORMAL`.

## Control Flow
In constant evaluation, floating inputs are classified by checking local `isnan`, `isinf`, zero magnitude, and subnormal magnitude against `numeric_limits<T>::min()`. Runtime calls delegate to `boost::math::fpclassify`. Integral inputs are cast to `double`.

## Dependencies
It depends on `ccmath/detail/config.hpp`, `boost/math/special_functions/fpclassify.hpp`, and local `abs`, `isinf`, `isnan`, and `isfinite`.

## Integration Points
It is included by `ccmath.hpp` and builds on lower-level ccmath classification helpers.

## Risks
Subnormal classification depends on `numeric_limits<T>::min()` and absolute-value behavior. Integral casting to `double` can lose exact magnitude but still classifies as normal/zero for ordinary finite values.

## Test/Build Signals
Signals include constexpr classification of NaN, infinities, zero, subnormal, normal, and integral values, plus runtime comparison with Boost.Math classification.
