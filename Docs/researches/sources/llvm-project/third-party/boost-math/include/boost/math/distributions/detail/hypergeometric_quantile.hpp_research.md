# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/detail/hypergeometric_quantile.hpp

## Purpose
This detail header implements hypergeometric discrete quantile calculation. It scans from the lower or upper support bound depending on target probability and applies policy-controlled discrete rounding.

## Important APIs/Data Structures
The main public helper is `hypergeometric_quantile<T, Policy>(p, q, r, n, N, pol)`, which delegates to `hypergeometric_quantile_imp`. Rounding helpers `round_x_from_p` and `round_x_from_q` are overloaded for discrete quantile policies: round down, up, inwards, outwards, and nearest.

## Control Flow
`hypergeometric_quantile_imp` computes support bounds and a fudge factor based on epsilon and population size. For lower-half probabilities it starts at the lower bound, accumulates PDF terms upward via recurrence, and stops near the target. For upper-half probabilities it starts at the upper bound, accumulates downward using the complement probability, and stops near the upper-tail target.

If initial PDF terms underflow to zero, the code advances quickly using log-PDF recurrence until values are representable, then recomputes a fresh PDF. Final `x` is adjusted by the policy-specific rounding helper.

## Dependencies
The header depends on policy error handling, `hypergeometric_pdf.hpp`, gamma logs, Boost numeric limits, prime-table metadata, and policy discrete quantile types.

## Integration Points
Hypergeometric distribution quantile overloads call this helper after validating distribution parameters and probabilities. The rounding policy aligns it with other discrete distributions in Boost.Math.

## Risks
The scan can be expensive for large supports, although recurrence and underflow skipping reduce cost. Rounding near jumps depends on a fudge factor, so subtle changes can alter boundary quantiles. The code uses casts through `int` while computing a lower bound, which is a hotspot for very large unsigned parameters.

## Test/Build Signals
Tests should cover every discrete quantile rounding policy, lower and upper tail paths, underflow skipping, boundary probabilities, and consistency with CDF definitions. Large-parameter tests should check for cast and recurrence issues.
