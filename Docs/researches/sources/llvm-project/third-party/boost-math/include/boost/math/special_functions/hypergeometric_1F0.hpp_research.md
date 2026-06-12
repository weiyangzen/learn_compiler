# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/hypergeometric_1F0.hpp

## Purpose
This header implements the simple hypergeometric function `1F0(a; ; z)` through its closed form `(1 - z)^(-a)`.

## Important APIs/Data Structures
- `detail::hypergeometric_1F0_imp(a, z, policy)` performs validation and evaluation.
- Public APIs: `hypergeometric_1F0(a, z, policy)` and default-policy overload.

## Control Flow
The implementation raises a pole error for `z == 1`. If `z > 1` and `a` is non-integral, it raises a domain error because the real-valued result would be complex. Otherwise it returns `pow(1 - z, -a)`. The public wrapper promotes the argument types, normalizes policy promotion behavior, and performs checked narrowing.

## Dependencies
The header depends on Boost policy support, policy error handling, and promotion utilities. It uses standard math through `BOOST_MATH_STD_USING`.

## Integration Points
This file is a lightweight member of the hypergeometric family and provides the direct closed-form path rather than using generic series machinery. It follows the same public API shape as other hypergeometric headers.

## Risks
The closed form inherits `pow` behavior for negative bases and integral-looking floating `a`. Domain detection uses `floor(a) != a`, which depends on exact representability. Overflow and underflow are left to the policy and platform math behavior.

## Test/Build Signals
Tests should cover `z = 0`, `z = 1`, `z > 1` with integral and non-integral `a`, large positive/negative exponents, and type-promotion behavior.
