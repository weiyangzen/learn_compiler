# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_rational.hpp

## Purpose
This header implements Luke-style rational approximations for `1F1(ap; cp; -z)` and `2F1(ap,bp;cp;-z)`.

## Important APIs/Data Structures
The exported detail functions are `hypergeometric_1F1_rational(ap,cp,zp,Policy)` and `hypergeometric_2F1_rational(ap,bp,cp,zp,n,Policy)`. The `1F1` function uses four levels of numerator/denominator recurrence state. The `2F1` function stores evolving constants in a fixed `std::array<T,9>`.

## Control Flow
Both functions convert input `zp` to Luke's internal `z = -zp`. `1F1` initializes the first three rational approximants, then iterates a three-term recurrence for numerator and denominator until relative change is small or the policy iteration budget is reached. `2F1` initializes three approximants and runs exactly up to the caller-provided `n`, updating the packed `d` array and recurrence multipliers each step.

## Dependencies
It includes `<array>` and expects Boost.Math policy iteration helpers, tools epsilon, and standard math to be visible from the including context.

## Integration Points
These rational approximations can be selected by higher-level hypergeometric dispatch code for specific parameter regions. They are low-level detail functions and perform minimal validation themselves.

## Risks
The `1F1` convergence condition appears unusual because it compares epsilon-scaled result against a relative delta expression; this deserves regression coverage. `2F1` does not have an internal convergence test and trusts `n`. Small denominator states can cause large numerical spikes or division by zero.

## Test/Build Signals
Tests should verify rational approximations over intended domains against high-precision references and include cases with fixed `n` variation for `2F1`. Regression tests should cover convergence stopping for `1F1`, small `cp`, and parameter sets that make recurrence denominators small.
