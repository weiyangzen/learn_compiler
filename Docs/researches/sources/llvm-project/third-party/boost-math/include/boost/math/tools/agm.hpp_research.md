# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/agm.hpp

## Purpose
This header implements the arithmetic-geometric mean for positive real inputs.

## Important APIs/Data Structures
- Public API: `boost::math::tools::agm(Real a, Real g)`.
- It uses `std::numeric_limits<Real>` for epsilon and NaN signaling.

## Control Flow
The function first enforces symmetry by swapping through recursion when `a < g`. Non-positive inputs return NaN if either is negative, or zero if one is zero. Positive inputs iterate arithmetic and geometric means until `a - g` is small relative to `g`, then perform a final averaging cleanup step.

## Dependencies
It includes `<limits>` and `<cmath>` for numeric limits and `sqrt`.

## Integration Points
The function is a small utility in `boost::math::tools` that can support elliptic-integral or numerical algorithms needing AGM convergence.

## Risks
The convergence criterion assumes ordered positive inputs and finite arithmetic. Infinite or NaN inputs are not explicitly handled. The recursive symmetry call is shallow but still depends on overload resolution and exact type behavior. Very unusual numeric types may not support the epsilon-based stopping rule well.

## Test/Build Signals
Tests should cover symmetry, equal inputs, zero and negative inputs, known AGM values, large and small magnitude values, NaN/infinity propagation, and custom real-like types where Boost.Math supports them.
