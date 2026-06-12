# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/beta.hpp

## Purpose
This header implements Boost.Math beta and incomplete beta functions, including normalized and unnormalized forms, complements, derivatives, and policy-aware public wrappers. It is one of the main numerical dispatch files for beta-family special functions.

## Important APIs/Data Structures
- Public APIs include `beta`, `ibeta`, `ibetac`, `beta` with an upper-limit argument, `betac`, and `ibeta_derivative`, each with policy and default-policy variants.
- Detail APIs include `beta_imp`, `ibeta_imp`, `ibeta_derivative_imp`, `ibeta_large_ab`, `binomial_ccdf`, `beta_small_b_large_a_series`, `ibeta_series`, continued-fraction helpers, and power-prefix helpers.
- Supporting structures include `Pn_size<T>` for series workspace sizing and Lanczos-related template parameters.
- Inversion support is included at the end through `detail/ibeta_inverse.hpp` and `detail/ibeta_inv_ab.hpp`.

## Control Flow
`beta_imp` validates positive arguments, handles tiny/special arguments, then either uses a Lanczos approximation or, when no Lanczos support exists, a slower gamma/recursion path. Incomplete beta control flow validates `a`, `b`, and `x`, handles endpoint and zero-parameter cases, optionally swaps `a/b` and `x/y` to compute the smaller tail, and selects among series expansions, continued fractions, finite sums for integer-like cases, large-parameter asymptotic approximations, and small-`b`/large-`a` expansions.

The public wrappers compute promoted/evaluation types, normalize policies, call the detail implementation with inversion and normalization flags, and narrow the result. Derivative computation separately handles endpoints and computes the beta PDF-style factor.

## Dependencies
Direct dependencies include Boost.Math config/type/precision/numeric tools, tuple and promotion tools, gamma, erf, `log1p`, `expm1`, truncation, Lanczos, policies, constants, `math_fwd.hpp`, `binomial.hpp`, factorials, and roots. It also brings in incomplete-beta inverse detail headers after the main namespace block.

## Integration Points
`binomial.hpp` depends on `beta.hpp` for large binomial coefficients, while this file includes `binomial.hpp` for internal beta/binomial distribution shortcuts. The header is a public API hub for distributions and inverse-beta algorithms elsewhere in Boost.Math. Policy behavior, Lanczos availability, and GPU support macros shape which paths are compiled.

## Risks
The dispatch tree is large and heavily threshold-driven; small condition changes can move inputs between algorithms with different accuracy profiles. Some paths swap parameters and invert the result, so complement handling is easy to regress. Endpoint and underflow/overflow behavior is policy-dependent. The mutual include relationship with `binomial.hpp` relies on include guards and declaration order. Large-parameter asymptotics and derivative paths are sensitive to cancellation in logarithmic power terms.

## Test/Build Signals
Signals include known beta values, normalized and unnormalized incomplete beta across all quadrants of parameter space, complement identity checks, endpoint behavior at `x == 0` and `x == 1`, derivative checks against finite differences, large `a/b`, small `a/b`, integer-parameter cases, policy variants, and builds with/without Lanczos or GPU support.
