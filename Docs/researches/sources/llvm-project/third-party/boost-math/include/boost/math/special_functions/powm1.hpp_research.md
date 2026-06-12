# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/powm1.hpp

## Purpose

This header implements `boost::math::powm1(x, y)`, a cancellation-aware computation of `pow(x, y) - 1`. It improves accuracy when the result is near zero and provides policy-aware handling for overflow and domain errors.

## Important APIs/Data Structures

- `detail::powm1_imp<T, Policy>(x, y, pol)` performs the core calculation for non-problematic sign cases.
- `detail::powm1_imp_dispatch<T, Policy>(x, y, pol)` handles negative bases, non-integral exponents, and parity of integral exponents before calling `powm1_imp`.
- Public `powm1(T1 a, T2 z)` promotes the arguments and uses the default policy.
- Public `powm1(T1 a, T2 z, const Policy& pol)` promotes the arguments and forwards the caller's policy.
- There are no custom persistent data structures.

## Control Flow

`powm1_imp_dispatch` first checks `signbit(x)`, intentionally including negative zero. If the base is negative, it requires `trunc(y) == y`; otherwise it raises a domain error because the result can be complex or undefined. For even integral exponents it calls `powm1_imp(-x, y, pol)`; for odd exponents it falls through to `powm1_imp(x, y, pol)`.

`powm1_imp` uses a cancellation-aware path when `fabs(y * (x - 1)) < 0.5` or `fabs(y) < 0.2`: it computes `l = y * log(x)` and, if `l < 0.5`, returns `expm1(l, pol)`. If `l` exceeds `log_max_value<T>()`, it raises overflow. Otherwise it computes `pow(x, y) - 1`, maps infinite results to overflow errors, maps NaN results to domain errors, and returns the finite value.

## Dependencies

The header includes Boost config, `math_fwd.hpp`, `log1p.hpp`, `expm1.hpp`, `trunc.hpp`, `sign.hpp`, and assertions. It also relies on standard `fabs`, `log`, and `pow` via `BOOST_MATH_STD_USING`, plus Boost policy error handling and numeric tools for `log_max_value`.

## Integration Points

`math_fwd.hpp` declares `powm1` and policy macro wrappers. Other Boost.Math headers use it in formulas where `pow(x, y) - 1` would lose precision, with inspected references in gamma and zeta code. It depends on `expm1` for accurate small exponentials and on truncation/sign helpers for negative-base validation.

## Risks

The decision thresholds for the `expm1(y*log(x))` path are heuristic and affect both accuracy and overflow behavior. Negative-base handling relies on comparing `trunc(y)` to `y`, which can be delicate for large floating exponents. Odd negative bases with integral exponent fall through to `std::pow`, so platform behavior still matters before NaN/domain mapping. Including `log1p.hpp` appears unnecessary in the current body but may be historical or transitive.

## Test/Build Signals

Tests should cover `x` near one, `y` near zero, large products that overflow, negative bases with even/odd integral exponents, negative bases with non-integral exponents, negative zero, NaN/infinity results from `pow`, and policy customization. Build checks should instantiate mixed argument types and ensure `math_fwd.hpp` declarations match public definitions.
