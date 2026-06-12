# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/ulp.hpp

## Purpose
`ulp.hpp` computes the unit in the last place for a value, giving the local representable spacing around a floating-point number.

## Important APIs/Data Structures
- `boost::math::ulp(val, pol)` returns the promoted ULP under policy error handling.
- `boost::math::ulp(val)` uses the default policy.
- `detail::ulp_imp` has binary-radix and non-binary-radix overloads selected by `std::numeric_limits<result_type>::radix`.

## Control Flow
The implementation promotes the input and classifies it. NaN raises a domain error. Infinity or magnitude at/above max value raises overflow with sign. Zero returns `detail::get_smallest_value<T>()`. Binary types compute an exponent with `frexp(abs(val), &expon)` and then `ldexp(1, expon - digits)`, falling back to the smallest value if the result underflows. Non-binary types use `ilogb` and `scalbn` with analogous logic.

## Dependencies
The header depends on `math_fwd.hpp`, policy error handling, fp classification, `next.hpp` for smallest-value helpers, and precision utilities. It uses standard numeric limits and math functions.

## Integration Points
`ulp` is part of the Boost.Math numerical diagnostics API and shares low-level floating spacing helpers with next/float-neighbor functionality. It integrates with Boost.Math policy handling for invalid and overflow cases.

## Risks
Behavior near maximum finite values is policy-dependent because overflow is raised. For non-specialized numeric limits, the binary dispatch condition treats the type as binary, but the implementation still needs meaningful math operations. Signed overflow return multiplies by sign, which relies on policy return semantics. Non-binary radix support is less commonly exercised.

## Test/Build Signals
Tests should cover zero, subnormal values, ordinary powers of two, values just below/above binade boundaries, negative values, maximum finite values, infinities, NaNs, and non-binary or custom numeric-limit types when available. Consistency with neighboring-value functions from `next.hpp` is an important regression check.
