# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/ellint_rg.hpp

## Purpose

This header implements Carlson's symmetric elliptic integral `R_G(x, y, z)`, exposed as `boost::math::ellint_rg`. It is used by the complete second-kind Legendre integral implementation in `ellint_2.hpp`.

The implementation sorts arguments to reduce cancellation, handles several special cases, and otherwise evaluates `RG` through a formula involving `RF`, `RD`, and a square-root term.

## Important APIs and Data Structures

Public APIs:

- `ellint_rg(T1 x, T2 y, T3 z)` evaluates `RG` with the default policy.
- `ellint_rg(T1 x, T2 y, T3 z, Policy const&)` evaluates with explicit policy control.

Internal API:

- `detail::ellint_rg_imp(x, y, z, pol)` performs validation, argument ordering, special cases, and computation.

Important local data:

- The function reorders `x`, `y`, and `z` so that `x >= z >= y`, which satisfies `(x-z)(y-z) >= 0` and reduces cancellation in the final formula.
- Zero-argument special handling uses arithmetic-geometric variables `xn`, `yn`, `x0`, `y0`, `sum`, and `sum_pow`.

## Control Flow

The public wrapper promotes and casts arguments, then calls `detail::ellint_rg_imp`.

`ellint_rg_imp` first rejects negative arguments. It then sorts the three inputs into the desired order while preserving symmetry. Special cases cover all equal arguments, two equal arguments, one zero argument, and combinations that can reduce to `RC`.

If the smallest argument is zero, the implementation swaps and uses a special arithmetic-geometric computation from Carlson's formulas, accumulating a correction sum before combining it with an `RF`-like term.

The generic result is:

`(z * RF(x, y, z) - (x-z)(y-z) * RD(x, y, z) / 3 + sqrt(x*y/z)) / 2`.

This formula depends on the earlier ordering to limit cancellation.

## Dependencies

This header includes and depends on:

- `ellint_rf.hpp` and `ellint_rd.hpp` for the generic formula.
- `ellint_rc_imp` through included Carlson dependencies for special cases.
- `pow.hpp` for squared terms.
- `constants.hpp` and `policies/error_handling.hpp`.
- Standard math functions `sqrt` and `fabs`.

## Integration Points

`ellint_2.hpp` calls `ellint_rg_imp(0, 1-k^2, 1, pol)` to compute complete E(k). Direct users can also call public `ellint_rg`.

Because `RG` calls both `RF` and `RD`, it depends on their convergence and domain behavior. It also uses `RC` indirectly for equal-argument simplifications.

## Risks

The argument-ordering swaps are not cosmetic; they protect the generic formula from cancellation. Removing or changing them can degrade accuracy for otherwise valid inputs.

The diagnostic function string in this header names `ellint_rf` in places where the API is `ellint_rg`, so error messages may be misleading. The zero-argument arithmetic-geometric branch contains cancellation-sensitive correction logic.

## Test and Build Signals

Build coverage should include direct public calls and indirect complete `ellint_2` calls. Numerical tests should cover all-equal inputs, two-equal inputs, zero arguments, reordered permutations of the same arguments, negative-argument domain errors, and cases with close `x`, `y`, and `z`.
