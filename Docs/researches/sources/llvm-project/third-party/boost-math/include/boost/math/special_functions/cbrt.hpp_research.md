# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/cbrt.hpp

## Purpose
This header implements `boost::math::cbrt`, a policy-aware cube-root function with a custom approximation/refinement path for normal builds and direct device-library calls for NVRTC builds.

## Important APIs/Data Structures
- Public APIs: `cbrt(T z, const Policy&)` and `cbrt(T z)`.
- Detail API: `detail::cbrt_imp(T z, const Policy&)`.
- Helper types: `big_int_type` and `largest_cbrt_int_type<T>` choose a shift type for exponent scaling.
- Static coefficient arrays provide the initial polynomial approximation and exponent-remainder correction factors.

## Control Flow
The normal path returns infinities and zero unchanged, rejects non-finite non-infinite inputs through policy domain handling, records sign, decomposes magnitude with `frexp`, evaluates a polynomial approximation on the mantissa, scales by the exponent divided by three, applies a correction for exponent remainder, and refines with inline Halley iteration. Near maximum exponent it uses a slower overflow-avoiding correction formula. NVRTC builds call `::cbrt` or `::cbrtf` directly.

## Dependencies
Normal builds include rational tools, type traits, integer types, policy error handling, `math_fwd.hpp`, and floating-point classification. The file is guarded by `BOOST_MATH_HAS_NVRTC` for CUDA runtime compilation.

## Integration Points
`detail/airy_ai_bi_zero.hpp` uses `boost::math::cbrt` in Airy zero asymptotic guesses. The public function follows Boost.Math promotion and evaluation-type patterns, but the NVRTC overloads return `double` for generic `T` and `float` for `float`.

## Risks
Initial approximation and Halley stopping thresholds depend on precision policy. Exponent scaling uses integer shifts when possible and `ldexp` as fallback; mistakes can overflow or underflow before refinement. Non-finite handling differs between normal and NVRTC paths. Negative inputs rely on sign restoration after positive-magnitude iteration.

## Test/Build Signals
Tests should include negative, positive, zero, infinities, NaN/domain policy, subnormal-like small values, near-maximum finite values, perfect cubes, random values checked by cubing the result, and NVRTC/GPU compilation when enabled.
