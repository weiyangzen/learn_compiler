# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/airy.hpp

## Purpose
This header provides Boost.Math's public Airy function entry points: `airy_ai`, `airy_bi`, their first derivatives, and zero-location APIs for Ai and Bi. It is a header-only numerical facade that combines Airy/Bessel identities, small-argument expansions, root-finding, result promotion, policy-driven error handling, and GPU-friendly annotations.

## Important APIs/Data Structures
- Public APIs: `airy_ai`, `airy_bi`, `airy_ai_prime`, `airy_bi_prime`, `airy_ai_zero`, and `airy_bi_zero`, each with policy and default-policy overloads.
- Range-output overloads write consecutive zeros through an `OutputIterator`.
- Detail APIs: `airy_ai_imp`, `airy_bi_imp`, `airy_ai_prime_imp`, `airy_bi_prime_imp`, `airy_ai_zero_imp`, and `airy_bi_zero_imp`.
- Types are selected through `tools::promote_args`, `policies::evaluation`, `policies::normalise`, and `policies::checked_narrowing_cast`.

## Control Flow
Function evaluation branches first on sign and very-small input. Near zero it uses hard-coded constants and short Taylor-style corrections; for positive inputs it maps Airy functions to modified Bessel `I`/`K`; for negative inputs it maps to cylindrical Bessel `J`. Derivative implementations follow the same sign-domain split with derivative-specific constants and Bessel combinations.

Zero evaluation validates positive rank, gets an initial negative-axis guess from `detail/airy_ai_bi_zero.hpp`, chooses a tolerance band based on rank, and refines with `tools::newton_raphson_iterate` using paired value/derivative function objects. Range overloads simply loop over ranks and delegate to the scalar zero APIs.

## Dependencies
Direct dependencies include Boost.Math config, numeric limits, precision tools, `bessel.hpp`, `cbrt.hpp`, Airy zero detail helpers, roots, policy error handling, and constants. Runtime math uses `fabs`, `sqrt`, and Bessel functions exposed by the included Bessel header.

## Integration Points
This file is a public Boost.Math special-function header and relies on `math_fwd.hpp` declarations, Boost policy semantics, and the Bessel implementation stack. The zero-finding path integrates tightly with `detail/airy_ai_bi_zero.hpp` because that detail file forward-declares the Airy implementation functions defined here.

## Risks
Accuracy depends on correct branch selection around zero, sign changes, and large ranks. Bessel-based formulas can overflow or lose precision in extreme regions. Zero-finding can fail if the initial guess or tolerance bracket is unsuitable, and policy changes affect whether failures throw, return infinities, or narrow silently. GPU-enabled builds depend on `BOOST_MATH_GPU_ENABLED` compatibility of all callees.

## Test/Build Signals
Useful signals are compile-only inclusion under C++ configurations with and without GPU macros, numeric spot checks for Ai/Bi and derivatives at negative, zero, and positive inputs, and zero-rank tests for invalid `m`, first ten tabulated zeros, and large-rank Newton convergence. Iterator overloads should be checked for count and rank sequencing.
