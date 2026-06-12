# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/math_fwd.hpp

## Purpose

This header is the omnibus forward-declaration and policy-wrapper surface for Boost.Math special functions. It lets implementation headers refer to each other without pulling in every definition, and it provides the `BOOST_MATH_DECLARE_SPECIAL_FUNCTIONS(Policy)` macro that declares forwarding wrappers bound to a specific policy type.

## Important APIs/Data Structures

- Forward declarations cover beta, error functions, orthogonal polynomials, elliptic integrals, factorial/gamma families, digamma/trigamma/polygamma, `log1p`, `log1pmx`, `expm1`, `powm1`, Bessel functions, classification/sign functions, exponential integrals, zeta, Owen's T, Jacobi functions, `pow<N>`, floating-next functions, Bernoulli/tangent numbers, Lambert W, and hypergeometric functions.
- `detail::ellint_3_result`, `detail::expint_result`, and `detail::bessel_traits` compute template result and optimization tags for overload families.
- `BOOST_MATH_DETAIL_LL_FUNC`, `BOOST_MATH_DETAIL_11_FUNC`, and `BOOST_MATH_DECLARE_SPECIAL_FUNCTIONS(Policy)` generate inline wrappers that forward to `boost::math::<function>(..., Policy())`.
- The `BOOST_MATH_HAS_NVRTC` branch provides a reduced declaration set suitable for NVRTC/GPU-oriented builds.

## Control Flow

This header is mostly declarative, so compile-time control flow is the relevant behavior. Preprocessor guards select the NVRTC subset or the full declaration set. In the full branch, declarations are organized by function families. The policy macro expands into many inline wrappers, each constructing a default `Policy()` object and forwarding to the canonical Boost.Math overload. Traits use conditional type logic to choose promoted result types and Bessel integer-optimization tags based on argument integrality and policy precision.

## Dependencies

Common dependencies include Boost.Math config, promotion/type traits, complex support, and policies. The non-NVRTC branch additionally includes `<vector>`, `<complex>`, `<type_traits>`, and `detail/round_fwd.hpp`. The header intentionally avoids including the implementation headers for the declared functions.

## Integration Points

This file is included by several headers in this group: `log1p.hpp`, `modf.hpp`, `owens_t.hpp`, `pow.hpp`, and `powm1.hpp`, and is conditionally avoided by some NVRTC paths. It declares the public signatures for `log1p`, `log1pmx`, `powm1`, `owens_t`, `pow<N>`, `nextafter`, `float_next`, `float_prior`, `float_distance`, `float_advance`, and `modf` wrappers that are implemented in other listed headers.

## Risks

Because this header centralizes a large cross-section of Boost.Math signatures, mismatches between declarations and implementation headers can cause hard-to-read template errors or ODR issues. Macro-generated wrappers are broad and can hide accidental signature mistakes. The policy wrappers contain several return-type casts and policy default constructions, so changes here can affect many downstream special functions. The NVRTC reduced branch may omit declarations available in the full branch.

## Test/Build Signals

Good signals include compiling representative headers that include only `math_fwd.hpp` before their implementation dependencies, instantiating `BOOST_MATH_DECLARE_SPECIAL_FUNCTIONS` with a custom policy, and compiling both regular and NVRTC-configured builds. Signature-level tests should ensure declared return types match implementation definitions for the functions in this group.
