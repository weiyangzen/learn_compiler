# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/owens_t.hpp

## Purpose

This header implements Owen's T function `T(h, a)` for Boost.Math, based on the Patefield and Tandy fast/accurate method selection paper. It provides ordinary precision and arbitrary-precision paths, argument reductions, and public policy-aware overloads.

## Important APIs/Data Structures

- Public `owens_t(T1 h, T2 a, const Policy& pol)` promotes arguments, chooses an evaluation type, and checked-narrows the result.
- Public `owens_t(T1 h, T2 a)` uses the default Boost.Math policy.
- Internal normal helpers `owens_t_znorm1` and `owens_t_znorm2` compute centered/tail normal probabilities through `erf` and `erfc`.
- `owens_t_compute_code` maps `(h, a)` ranges into an implementation code using static `hrange`, `arange`, and `select` tables.
- `owens_t_get_order` chooses method order by policy precision.
- Methods `owens_t_T1` through `owens_t_T6`, plus precision-specialized `T3` and `T5`, implement the paper's computational formulas.
- Arbitrary-precision helpers include accelerated T1/T2 series and `T4_mp`.

## Control Flow

The internal `detail::owens_t` first uses symmetry `T(-h,a) == T(h,a)` and later applies `T(h,-a) == -T(h,a)`. For `|a| <= 1`, it dispatches directly on `(h, |a|, |a|h)`. For `|a| > 1`, it applies equation-based remapping using either lower-centered or upper-tail normal forms depending on whether `h <= 0.67`.

The dispatcher handles special cases `h == 0`, `a == 0`, and `a == 1`. For precision up to 64 bits it computes a code and method order, then switches among methods T1 through T6. For higher precision it attempts accelerated T1 and T2 based on `ah`, falls back to multiprecision T4, and finally falls back to the 64-bit dispatcher if no higher-precision path reaches the target error. Precision tag `0` chooses at runtime based on `tools::digits<RealType>()`.

## Dependencies

The header includes `math_fwd.hpp`, `erf.hpp`, `expm1.hpp`, Boost exception/assertion utilities, constants, big constants, `<stdexcept>`, and `<cmath>`. It uses policy precision, policy epsilon, max iteration and evaluation error handling, promotion, checked narrowing, and standard math functions.

## Integration Points

`math_fwd.hpp` declares `owens_t` and macro policy wrappers. The implementation depends on Boost's error-function family and is likely consumed by statistical distribution code that needs bivariate-normal-related probabilities. Because the public overloads are policy-aware, callers can control evaluation and narrowing behavior consistently with other Boost.Math special functions.

## Risks

The method selection tables and coefficient arrays are dense numerical data; table corruption or precision-tag mistakes would cause accuracy regressions in specific regions. Arbitrary-precision paths intentionally catch evaluation failures and try alternatives, so exception-disabled builds and policy settings need attention. Some series can diverge or stop alternating, and the code contains explicit guard logic for those cases. Edge cases around very large `a`, tiny `h`, and cancellation in remapping are numerically sensitive.

## Test/Build Signals

Tests should compare against high-precision reference values across all table regions, special cases, signs of `h` and `a`, `|a| <= 1` and `|a| > 1`, precision tags for double/long double/multiprecision, and policy error behavior. Build checks should include GCC float128 warning suppression paths, MSVC warning pragmas, and exception/no-exception configurations.
