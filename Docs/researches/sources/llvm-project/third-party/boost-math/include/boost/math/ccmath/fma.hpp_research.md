# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/fma.hpp

## Purpose
This header provides constexpr-capable fused multiply-add APIs: `fma`, `fmaf`, and `fmal`.

## Important APIs/Data Structures
The core helper is `detail::fma_imp<T>`. Public APIs include same-type floating `fma(Real, Real, Real)`, mixed-type `fma(T1, T2, T3)`, and float/long-double wrappers.

## Control Flow
In constant evaluation, the function handles invalid zero-times-infinity and NaN inputs by returning quiet NaN. It then calls `fma_imp`, which uses GCC builtins for float/double/long double when available, otherwise computes `(x * y) + z`. Runtime calls delegate to `std::fma`. Mixed-type constant evaluation manually selects a promoted type using epsilon comparisons.

## Dependencies
It depends on `ccmath/detail/config.hpp`, local `isinf.hpp`, `isnan.hpp`, and standard numeric limits/macros brought through config.

## Integration Points
It is included by `ccmath.hpp` and provides constexpr support for algorithms that benefit from fma syntax.

## Risks
The fallback `(x * y) + z` is not truly fused and can differ from `std::fma` rounding. Mixed-type promotion logic is custom and can behave differently from standard overload resolution. Builtin use is compiler-specific.

## Test/Build Signals
Signals include constexpr NaN/inf invalid cases, mixed-type return behavior, runtime parity with `std::fma`, and compiler coverage with and without GCC builtins.
