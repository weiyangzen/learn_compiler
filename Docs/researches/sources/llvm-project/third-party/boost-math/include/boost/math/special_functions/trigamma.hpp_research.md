# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/trigamma.hpp

## Purpose
`trigamma.hpp` implements the trigamma function, the first derivative of the digamma function and the order-1 polygamma function. It provides reflection for negative arguments, recurrence for small positive arguments, and precision-specific rational approximations.

## Important APIs/Data Structures
- `boost::math::trigamma(x, pol)` returns the promoted result under the supplied policy.
- `boost::math::trigamma(x)` uses the default policy.
- `detail::trigamma_dispatch` handles reflection, poles, and recurrence before approximation.
- `detail::trigamma_prec` has precision-tagged overloads for 53-bit, 64-bit, and 113-bit precision; unsupported precision tag `0` delegates to `polygamma_imp(1, x, pol)` when NVRTC is not active.
- Approximation data consists of static polynomial coefficient arrays evaluated by `tools::evaluate_polynomial`.

## Control Flow
The public function selects a value type, precision tag, and normalized forwarding policy. `trigamma_dispatch` reflects nonpositive non-integers using `psi1(x) = pi^2 / sin^2(pi*x) - psi1(1-x)` and raises a pole error for nonpositive integers. For `0 < x < 1`, it adds `1/(x*x)` and shifts to `x + 1`. Positive shifted values then enter a precision-specific rational approximation split across ranges such as `[1,2]`, `(2,4]`, `(4,inf]`, or wider ranges for higher precision.

## Dependencies
The header depends on Boost.Math rational evaluation, promotion, big constants, type traits, policies, constants, `sin_pi.hpp`, and `pow.hpp`. Outside NVRTC it also includes `math_fwd.hpp`, `polygamma.hpp`, and series utilities. It uses GCC system-header handling for float128 pedantic constant warnings.

## Integration Points
`trigamma` is a public special function and integrates with `polygamma`, `sin_pi`, Boost constants, and policy-based evaluation/narrowing. Other Boost.Math routines can use it directly or via polygamma relationships.

## Risks
Near poles and negative integers, tiny errors in `sin_pi` or argument classification are magnified by the squared sine denominator. Precision-tag coverage falls back to generic polygamma for unsupported precisions, which may have different performance and accuracy. The approximation tables are sensitive constants. NVRTC configuration excludes the generic polygamma fallback declarations and must rely on supported precision paths.

## Test/Build Signals
Tests should cover positive small values, range-split boundaries, large values, negative nonintegers via reflection, nonpositive integer poles, and precision-specific builds for double, long double, and float128-like types. Accuracy should be checked against high-precision references and against `polygamma(1, x)` consistency where available.
