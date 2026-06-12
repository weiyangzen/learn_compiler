# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_pade.hpp

## Purpose
This header implements Luke-style Pade approximations for selected hypergeometric cases: `1F1(1; cp; -z)` and `2F1(1, bp; cp; -z)`.

## Important APIs/Data Structures
The APIs are `hypergeometric_1F1_pade(cp,zp,Policy)` and `hypergeometric_2F1_pade(bp,cp,zp,Policy)`. Both maintain numerator and denominator recurrence state (`a0/a1/a2`, `b0/b1/b2`) and multipliers from Luke's recurrence formulas.

## Control Flow
Each function negates `zp` to match Luke's `-z` convention, initializes low-order rational approximants, then iterates recurrence multipliers until the result stabilizes or the policy max-series iteration count is reached. The `1F1` version updates every two `ct1` units; the `2F1` version increments `ct1` and `xi1` according to the two-parameter recurrence.

## Dependencies
The file has no explicit includes and expects standard math, Boost.Math policy iteration limits, and tools epsilon to be visible from the including context.

## Integration Points
These are approximation backends for hypergeometric dispatchers that can use rational/Pade approximations instead of direct series. They live in `detail` and assume callers choose an appropriate domain.

## Risks
There is no policy error if convergence is not reached; the loop simply returns the last approximant. Division by small recurrence denominators can magnify error. The API ignores the policy object except for iteration count, so error-handling policies are not fully reflected.

## Test/Build Signals
Tests should compare against high-precision `1F1` and `2F1` references for the domains where Luke approximations are selected. Boundary tests should include slow convergence, small `cp`, and large `zp`. Build checks should ensure this header is included only where `BOOST_MATH_STD_USING` and policy helpers are already available.
