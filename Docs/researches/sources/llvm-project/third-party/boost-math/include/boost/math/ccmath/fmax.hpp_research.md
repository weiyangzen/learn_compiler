# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/fmax.hpp

## Purpose
This header implements constexpr-capable maximum functions `fmax`, `fmaxf`, and `fmaxl`.

## Important APIs/Data Structures
It defines `detail::fmax_impl<T>`, same-type floating overloads, mixed-type overloads using `boost::math::tools::promote_args_t`, and float/long-double wrappers.

## Control Flow
Constant evaluation returns the non-NaN operand when exactly one operand is NaN; otherwise it compares `x > y` and returns the larger value. Runtime calls delegate to `std::fmax`.

## Dependencies
It depends on `ccmath/detail/config.hpp`, Boost.Math promotion, and local `isnan.hpp`.

## Integration Points
It is included by `ccmath.hpp` and supplies constexpr min/max-style behavior for numeric algorithms.

## Risks
Equal-value and signed-zero behavior follows the simple comparison helper and may not preserve the same operand semantics as every library implementation. NaN handling returns the other operand but does not canonicalize payloads.

## Test/Build Signals
Signals include constexpr tests for ordered pairs, equal pairs, signed zeros, mixed types, one-NaN/two-NaN cases, and runtime parity with `std::fmax`.
