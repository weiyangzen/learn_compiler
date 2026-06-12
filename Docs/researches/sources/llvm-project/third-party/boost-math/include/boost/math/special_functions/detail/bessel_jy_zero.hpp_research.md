# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_jy_zero.hpp

## Purpose
This header estimates positive real zeros of cylindrical Bessel `J_v` and Neumann `Y_v` functions. It supplies initial guesses and function objects used by zero-finding routines for positive and negative orders.

## Important APIs/Data Structures
The code lives under `boost::math::detail::bessel_zero`. Shared helpers include `equation_nist_10_21_19`, `equation_as_9_3_39_and_its_derivative`, and `equation_as_9_5_26`. J-specific helpers include `cyl_bessel_j_zero_detail::initial_guess`, `function_object_jv`, and `function_object_jv_and_jv_prime`; Y-specific helpers mirror these as `cyl_neumann_zero_detail::initial_guess`, `function_object_yv`, and `function_object_yv_and_yv_prime`.

## Control Flow
For positive order, first roots use empirical polynomial fits for `v < 2.2` and NIST large-order formulas otherwise. Later roots use McMahon/NIST estimates for small order or Airy-zero-based A&S uniform asymptotic estimates for larger order. Negative orders are bracketed using interlacing roots from related positive-order J or Y functions, then refined by a fixed number of bisection iterations. Function objects call the documented top-level `cyl_bessel_j` and `cyl_neumann` APIs and compute derivatives from recurrence identities.

## Dependencies
The header includes Boost config, tuple, precision, integer types, root-finding tools, constants, `cbrt`, Airy zero detail helpers, and normally `math_fwd.hpp`. CUDA diagnostic pragmas are conditionally used.

## Integration Points
Public zero-finding functions for `cyl_bessel_j_zero` and `cyl_neumann_zero` use these estimates before final root refinement. The helper deliberately calls top-level Bessel APIs so integer-order optimizations remain visible.

## Risks
Initial guesses are empirical or asymptotic and can degrade near negative-order discontinuities or low-order first roots. Bracketing loops for negative order depend on sign changes and can be sensitive to Bessel evaluation accuracy. CUDA builds rely on diagnostic suppression around this header.

## Test/Build Signals
Tests should cover first and later zeros, small and large positive order, negative order, negative half-integer neighborhoods, and derivative-returning function objects. Build checks should include CUDA-enabled and regular host builds.
