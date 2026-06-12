# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/hypergeometric_2F0.hpp

## Purpose
This header implements `2F0(a1, a2; ; z)`, which is generally divergent unless one numerator parameter is a nonpositive integer, with special polynomial and continued-fraction paths.

## Important APIs/Data Structures
- `detail::hypergeometric_2F0_cf<T>` generates continued-fraction terms.
- `detail::hypergeometric_2F0_cf_imp` evaluates the continued fraction.
- `detail::hypergeometric_2F0_imp` performs parameter normalization and method selection.
- Public APIs: `hypergeometric_2F0(a1, a2, z, policy)` and default-policy overload.

## Control Flow
The implementation returns `1` for `z == 0`. Unless `asymptotic` is requested, it requires at least one numerator parameter to be an integer that is not positive; otherwise it raises overflow because the series diverges. It swaps parameters so `a1` is the terminating parameter when possible. Special cases use Hermite polynomials when `a1 == a2 - 1/2` and `z < 0`, or associated Laguerre polynomials when both parameters are suitable negative integers. For alternating and initially problematic terms, it uses the continued fraction; otherwise it uses the generic terminating series.

## Dependencies
The header depends on Boost policies, hypergeometric series helpers, `laguerre.hpp`, `hermite.hpp`, and continued-fraction tools.

## Integration Points
It composes identities from other Boost.Math polynomial headers and uses the same policy/promotion wrapper style as other hypergeometric APIs.

## Risks
The function is mathematically divergent for most parameters, so domain detection is central. Integer checks rely on floating equality with `floor`. Special polynomial identities can overflow for high degree or small `abs(z)`. Continued-fraction convergence is policy-limited.

## Test/Build Signals
Tests should cover divergent nonterminating inputs, terminating negative-integer parameters in either order, Hermite and Laguerre identity branches, continued-fraction branch conditions, and policy iteration errors.
