# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/jacobi_elliptic.hpp

## Purpose
This header implements Jacobi elliptic functions `sn`, `cn`, `dn`, and derived quotient/reciprocal combinations for real modulus and argument.

## Important APIs/Data Structures
- `detail::jacobi_imp(x, k, cn*, dn*, policy, function)` computes `sn` and optionally fills `cn`/`dn`.
- `detail::jacobi_recurse` performs the arithmetic-geometric-mean style recursive reduction.
- Public APIs include `jacobi_elliptic`, `jacobi_sn`, `jacobi_cn`, `jacobi_dn`, `jacobi_cd`, `jacobi_dc`, `jacobi_ns`, `jacobi_sd`, `jacobi_ds`, `jacobi_nc`, `jacobi_nd`, `jacobi_sc`, and `jacobi_cs`.

## Control Flow
`jacobi_imp` rejects negative modulus `k`, transforms `k > 1` by evaluating at `x * k` and reciprocal modulus, and handles special cases `x == 0`, `k == 0`, and `k == 1`. For very small `k`, it uses asymptotic formulas from Abramowitz and Stegun. Otherwise it computes the complementary modulus, recursively builds transformed angles with `jacobi_recurse`, and returns `sn = sin(T0)`, `cn = cos(T0)`, and `dn = cos(T0) / cos(T1 - T0)`. Derived public functions call `jacobi_elliptic` and form ratios such as `cn/dn` or reciprocals such as `1/sn`.

## Dependencies
The header depends on Boost precision and promotion tools, policy error handling, and math forward declarations.

## Integration Points
It follows Boost.Math policy normalization and checked-narrowing conventions. The lower-level `jacobi_elliptic` API computes three base functions in one call, which derived wrappers reuse.

## Risks
Derived reciprocal functions can divide by zero. The `k > 1` transformation depends on recursive evaluation and pointer outputs. The near-`k == 1` asymptotic block is disabled, so difficult values rely on the general recursion. Negative modulus is rejected even though some analytic extensions exist.

## Test/Build Signals
Tests should cover `k = 0`, `k = 1`, `k > 1`, negative `k` policy errors, small-`k` asymptotic branch, quotient identities, reciprocal singularities, and consistency among `sn`, `cn`, and `dn`.
