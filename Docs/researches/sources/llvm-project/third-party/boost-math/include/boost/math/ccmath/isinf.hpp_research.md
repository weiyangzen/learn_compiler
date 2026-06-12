# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/isinf.hpp

## Purpose
This header provides constexpr-capable infinity classification through `boost::math::ccmath::isinf`.

## Important APIs/Data Structures
The public API is templated `isinf(T)`, protected from macro substitution with `BOOST_MATH_PREVENT_MACRO_SUBSTITUTION`.

## Control Flow
In constant evaluation, signed types compare both `x` and `-x` against `numeric_limits<T>::infinity()`, while unsigned types compare `x` directly. Runtime calls delegate to `boost::math::isinf`, casting integral inputs to `double`.

## Dependencies
It depends on `boost/math/special_functions/fpclassify.hpp` and `ccmath/detail/config.hpp`. It also contains Clang diagnostic pragmas for infinity-related warnings.

## Integration Points
It is a foundational ccmath classifier used by many other headers for special-case handling.

## Risks
Types without meaningful `numeric_limits<T>::infinity()` can produce surprising constant-evaluated results. Compiler diagnostic pragmas are Clang-specific and guarded.

## Test/Build Signals
Signals include constexpr tests for positive/negative infinity, finite values, NaN, integral values, and runtime parity with Boost.Math `isinf`.
