# Research: sources/llvm-project/third-party/boost-math/include/boost/math/bindings/detail/big_digamma.hpp

## Purpose
This detail header implements high-precision digamma support for arbitrary-precision binding types. It provides a rational approximation and reflection handling used by the MPFR, mpreal, and NTL bindings.

## Important APIs/Data Structures
The public-in-detail functions are `boost::math::detail::big_digamma_helper<T>(T)` and `boost::math::detail::big_digamma<T>(T)`. The helper stores large static coefficient arrays `P`, `Q`, and derivative-style coefficients used with Boost.Math rational evaluation. Constants are expressed with `BOOST_MATH_BIG_CONSTANT` and the target type's numeric traits.

## Control Flow
`big_digamma` checks negative inputs first. For negative `x`, it applies the digamma reflection identity by evaluating `big_digamma_helper(1 - x)` and adding a cotangent term expressed through `pi` and `tan`. Non-negative inputs go directly to `big_digamma_helper`, which evaluates the high-degree rational approximation.

## Dependencies
It depends on Boost.Math rational evaluation tools, policy error handling, constants, config, and big-constant construction. Callers must provide a type `T` with high-precision arithmetic, constants support, and trigonometric ADL support.

## Integration Points
Binding headers select this implementation inside their specialized `digamma_imp` paths, allowing Boost.Math special functions to work with external arbitrary-precision real types.

## Risks
The approximation is coefficient-heavy and sensitive to precision, rounding, and type conversion behavior. Reflection near poles can magnify error or hit domain/pole handling in callers. Static coefficient initialization can affect compile time and binary size.

## Test/Build Signals
Signals include successful compilation for each bound type and numeric tests comparing digamma values, especially negative arguments, poles, and high-precision regimes near 100 decimal digits.
