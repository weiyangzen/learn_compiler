# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/igamma_large.hpp

## Purpose
Supplies Temme large-parameter asymptotic approximations for the incomplete gamma functions. The header specializes `igamma_temme_large` by numeric precision so gamma implementations can use precomputed rational/polynomial expansions for large `a` and `x`.

## Important APIs/Data Structures
- `detail::igamma_temme_large(T, T, Policy, integral_constant<int, 0>)` is a fallback returning zero.
- Specializations for 24-, 53-, 64-, and 113-bit precision implement approximation tables for float, double, extended, and quad-like cases.
- Each specialization computes an eta/sigma-style variable from `a` and `x`, evaluates coefficient expansions, and adjusts sign/complement behavior when `x < a`.

## Control Flow
- The selected overload is driven by an `integral_constant<int, digits>` argument supplied by the caller.
- For supported precisions, the routine computes the large-parameter expansion, with an early sign decision based on whether `x < a`.
- Precision-specific coefficient blocks are evaluated to form the correction series and final result.
- Float and double-like paths contain type-specific return adjustments to keep accuracy and overflow behavior in range.
- GPU builds exclude unsupported high-precision host-only paths via `BOOST_MATH_HAS_GPU_SUPPORT` guards.

## Dependencies
- Includes Boost.Math config and type traits.
- Uses elementary functions, Boost constants, coefficient evaluation helpers, and policy-provided error/precision context through callers.
- Conditional support for `__float128` is gated by compiler and `BOOST_MATH_USE_FLOAT128`.

## Integration Points
- Intended for inclusion by the incomplete gamma implementation in `gamma.hpp` and related detail code.
- Complements `igamma_inverse.hpp`: this file evaluates large-parameter forward ratios, while the inverse code refines guesses using forward incomplete gamma values.
- The precision dispatch pattern matches Boost.Math's Lanczos and rational-approximation infrastructure.

## Risks
- Coefficient tables are precision-specific; accidental edits or formatting conversions can silently degrade numerical accuracy.
- The expansion is only appropriate for large-parameter regions selected by the caller, so incorrect dispatch thresholds outside this header would produce poor results.
- GPU support and `__float128` availability change which overloads are compiled, making platform matrix coverage important.

## Test/Build Signals
- Tests should compare against high-precision reference values for `x < a`, `x == a` neighborhoods, and `x > a` at each supported precision.
- Build signals include `BOOST_MATH_HAS_GPU_SUPPORT`, `BOOST_MATH_USE_FLOAT128`, GCC/Clang float128 support, and long-double precision variants.
- Regression tests should stress large `a` with `x` close to `a`, where cancellation in the eta transform is most sensitive.
