# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/fpclassify.hpp

## Purpose
This header supplies Boost.Math floating-point classification helpers: `fpclassify`, `isnan`, `isinf`, `isfinite`, and `isnormal`. It abstracts over C99 library support, GPU/device builds, compiler quirks, `__float128`, integral arguments, and bit-level fallback classification.

## Important APIs/Data Structures
- Public functions in `boost::math`: `(fpclassify)(T)`, `(isnan)(T)`, `(isinf)(T)`, `(isfinite)(T)`, `(isnormal)(T)`.
- GPU-specialized overloads for `float` and `double` use direct comparisons and `FLT_*`/`DBL_*` limits.
- `boost::math_detail::is_nan_helper` avoids macro recursion from platform `isnan`.
- `detail::fpclassify_imp`, `isfinite_impl`, `isnormal_impl`, `isinf_impl`, and `isnan_impl` select native, generic, or bit-copy algorithms through traits from `detail/fp_traits.hpp`.

## Control Flow
When GPU support is enabled, classification is implemented with simple comparisons and explicit finite/normal thresholds. Otherwise the file first tries native C99-style functions when available. If not, it uses type traits describing the floating representation; IEEE-style paths copy leading or all significant bits and mask exponent/significand fields. If representation details are unavailable, generic fallback logic compares against `numeric_limits` values. Integral overloads at the end classify integers as finite/non-NaN/non-infinite and use generic `fpclassify`.

## Dependencies
The header depends on Boost.Math config, real casting, math forward declarations, `detail/fp_traits.hpp`, Boost type traits, standard `<limits>`, `<type_traits>`, and `<cmath>`. Optional quadmath support is used when `BOOST_MATH_USE_FLOAT128` and `quadmath.h` are available.

## Integration Points
Many Boost.Math special functions include this header for domain and overflow checks. The careful parenthesized function names protect against macro collisions in platform headers.

## Risks
Bit-level classification is highly platform-sensitive. Fast-math compiler options can invalidate NaN/infinity assumptions. `__float128` fallback paths may degrade to `double` classification if quadmath is absent. Macro interactions are a persistent build risk.

## Test/Build Signals
Build coverage should include C99 and non-C99 configurations, GPU macro paths if available, `float`, `double`, `long double`, integral types, and optional `__float128`. Runtime tests should classify zero, subnormal, normal, infinity, quiet NaN, and signaling-NaN-like payloads where the platform supports them.
