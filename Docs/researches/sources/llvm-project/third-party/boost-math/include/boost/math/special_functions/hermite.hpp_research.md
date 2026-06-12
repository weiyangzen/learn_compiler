# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/hermite.hpp

## Purpose
This header evaluates physicists' Hermite polynomials using a simple recurrence and Boost.Math policy-controlled result promotion.

## Important APIs/Data Structures
- `hermite_next(unsigned n, T1 x, T2 Hn, T3 Hnm1)` exposes one recurrence step.
- `detail::hermite_imp(unsigned n, T x)` performs the iterative recurrence.
- `hermite(unsigned n, T x, const Policy&)` and `hermite(unsigned n, T x)` are the public wrappers.

## Control Flow
`hermite_imp` seeds `H_0 = 1` and `H_1 = 2x`, returns immediately for `n == 0`, then loops while `c < n`. Each iteration swaps the previous two values and computes `H_{c+1} = 2x H_c - 2c H_{c-1}` via `hermite_next`. The public wrapper promotes input type, selects the policy evaluation type, invokes the implementation, and applies `checked_narrowing_cast`.

## Dependencies
The file depends on Boost config, promotion utilities, math forward declarations, and policy error handling.

## Integration Points
The function is used by other special-function identities, including the `hypergeometric_2F0` special case. The exported `hermite_next` lets external recurrence-based code share the exact recurrence convention.

## Risks
Large degree or large `abs(x)` can overflow or suffer recurrence instability. There is no domain validation because Hermite polynomials are defined for all real `x`, but numeric range remains caller- and policy-dependent.

## Test/Build Signals
Tests should verify low-degree closed forms, recurrence consistency through `hermite_next`, type promotion, policy narrowing behavior, and values used by hypergeometric identities.
