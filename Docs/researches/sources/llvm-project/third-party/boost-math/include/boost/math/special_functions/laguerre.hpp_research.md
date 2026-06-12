# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/laguerre.hpp

## Purpose
This header implements ordinary and associated Laguerre polynomials through recurrence formulas with Boost.Math promotion and policy-controlled narrowing.

## Important APIs/Data Structures
- `laguerre_next(unsigned n, T1 x, T2 Ln, T3 Lnm1)` performs one ordinary recurrence step.
- `detail::laguerre_imp(unsigned n, T x)` evaluates ordinary Laguerre polynomials.
- `laguerre(unsigned n, T x, policy)` and default-policy overload expose ordinary polynomials.
- `laguerre_next(unsigned n, unsigned l, T1 x, T2 Pl, T3 Plm1)` performs one associated recurrence step.
- `detail::laguerre_imp(unsigned n, unsigned m, T x, policy)` and `laguerre(unsigned n, unsigned m, T x, policy)` evaluate associated polynomials.

## Control Flow
The ordinary implementation seeds `L_0 = 1` and `L_1 = 1 - x`, returns immediately for `n == 0`, and iterates the three-term recurrence until degree `n`. The associated implementation returns the ordinary polynomial when `m == 0`, returns `1` for `n == 0`, seeds `m + 1 - x`, and iterates the associated recurrence. Public wrappers promote and evaluate in policy-selected types, then narrow the result.

## Dependencies
The header depends on math forward declarations, Boost config, and policy error handling.

## Integration Points
`hypergeometric_2F0.hpp` uses associated Laguerre identities for terminating `2F0` cases. The overload set also supports policy dispatch through `laguerre_result` and `policies::is_policy` from forward declarations.

## Risks
Large degree, large associated order, or large `abs(x)` can overflow or produce recurrence instability. The dispatch overload that accepts `m` and `x` depends on policy-detection traits, so ambiguous call patterns should be tested.

## Test/Build Signals
Tests should cover low-degree ordinary and associated closed forms, `m == 0` delegation, recurrence-step helpers, policy overloads, type promotion, and the terminating hypergeometric identity that consumes Laguerre results.
