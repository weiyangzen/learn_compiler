# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_asym.hpp

## Purpose
This header implements a large-`|z|` asymptotic expansion for `1F1` based on DLMF 13.7.1 and a predicate that estimates when that expansion is safe.

## Important APIs/Data Structures
`hypergeometric_1F1_asym_large_z_series(a,b,z,pol,log_scaling)` computes the approximation. `hypergeometric_1F1_asym_region(a,b,z,pol)` decides whether to use it. The series is effectively a checked `2F0`-style asymptotic sum with explicit cancellation and divergence checks.

## Control Flow
For negative `z`, the evaluator applies Kummer's relation by replacing `a` with `b-a` and using `-z`, without an exponential prefix. For positive `z`, it extracts integer exponential scaling into `log_scaling`. It computes the gamma/power prefix directly for small `a,b`, or via logs and gamma signs for larger parameters. It then iterates terms involving `(1-a)_k` and `(b-a)_k / z^k`, stopping when terms are small enough, raising errors for cancellation, excessive iterations, or divergent growth.

## Dependencies
It includes `boost/math/special_functions/gamma.hpp` and `boost/math/special_functions/hypergeometric_2F0.hpp`, and uses Boost policies, `lltrunc`, standard math, and optional MSVC warning pragmas.

## Integration Points
The main `1F1` dispatcher can call the region predicate before using the asymptotic evaluator. The implementation uses the same `log_scaling` convention as other `1F1` internals.

## Risks
The method does not support negative integer `a` or `b` in the active region. The region predicate is heuristic, based on expected term shrinkage after half the target digits, and can reject valid cases or accept marginal ones. Cancellation checks intentionally raise evaluation errors when too many bits are lost.

## Test/Build Signals
Tests should verify Kummer-transformed negative `z`, positive large `z`, excluded negative integer parameters, and the `fabs(z) < 40` rejection rule. Accuracy tests should compare both predicate decisions and evaluator outputs against high-precision references near the heuristic threshold.
