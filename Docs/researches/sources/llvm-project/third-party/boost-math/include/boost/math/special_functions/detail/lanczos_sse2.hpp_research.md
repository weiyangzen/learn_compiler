# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/lanczos_sse2.hpp

## Purpose
Provides SSE2-optimized specializations of the `lanczos13m53` Lanczos coefficient sums for double precision. These routines accelerate gamma-family calculations by evaluating paired numerator and denominator polynomials with SIMD intrinsics.

## Important APIs/Data Structures
- `lanczos13m53::lanczos_sum<double>` evaluates the ordinary Lanczos rational sum.
- `lanczos13m53::lanczos_sum_expG_scaled<double>` evaluates the scaled variant used by gamma/log-gamma implementations.
- `ALIGN16` coefficient arrays hold interleaved numerator and denominator coefficients for aligned SSE loads.
- MSVC-only `long double` overloads forward to double when `sizeof(long double) == sizeof(double)`.

## Control Flow
- Each double specialization checks an empirically chosen `lim`; beyond it, the code falls back to scalar Horner evaluation because the SSE2 path is known to degrade.
- Below the limit, the function loads coefficient pairs with `__m128d`, evaluates the rational polynomial in vector form, stores two lanes, and returns numerator divided by denominator.
- The scaled and unscaled variants differ only in coefficient tables and safe limit values.

## Dependencies
- Includes `<emmintrin.h>` and uses SSE2 intrinsics such as packed double loads, multiply/add operations, and aligned storage.
- Defines `ALIGN16` differently for GCC/PGI/SunPro and MSVC.
- Depends on the `lanczos13m53` type declared in the general Boost.Math Lanczos header.

## Integration Points
- Used by Boost.Math gamma, beta, and related special functions that select the `lanczos13m53` approximation.
- This is an architecture-specific optimization layer; correctness must remain equivalent to the generic Lanczos implementation.
- MSVC long-double forwarding integrates with platforms where `long double` is not a wider type.

## Risks
- Alignment requirements are strict; coefficient and temporary arrays must remain 16-byte aligned for the intrinsic loads/stores used here.
- The empirical upper limits are safety gates; raising them can reintroduce bad SSE2 behavior for very large `x`.
- This header assumes SSE2 availability wherever it is included; build-system or preprocessor misuse can break non-SSE targets.

## Test/Build Signals
- Build tests should compile with MSVC, GCC/Clang-style compilers, and configurations where long double equals double.
- Numerical tests should compare the SSE2 and scalar Lanczos sums around ordinary values and just below/above each `lim`.
- Sanitizer or debug builds can catch alignment regressions if coefficient storage is accidentally changed.
