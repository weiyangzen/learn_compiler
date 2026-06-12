# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/digamma.hpp

## Purpose

`digamma.hpp` implements `boost::math::digamma`, the logarithmic derivative of the gamma function, for floating and multiprecision numeric types. It combines reflection, recurrence, rational approximations on `[1, 2]`, and asymptotic expansions selected by precision and policy.

## Important APIs/Data Structures

- `digamma(T x)` is the default public overload using `policies::policy<>`.
- `digamma(T x, const Policy&)` promotes/evaluates the argument according to Boost.Math policies and returns a narrowed result.
- `detail::digamma_imp(x, tag, policy)` handles domain logic, reflection, recurrence, and approximation selection.
- `detail::digamma_imp_1_2(x, precision_tag)` provides rational approximations around the positive root for `24`, `53`, `64`, and `113` bit precision tags.
- `detail::digamma_imp_large(...)` provides asymptotic expansions for large `x`, including a generic Bernoulli-series path for precision tag `0`.
- `detail::digamma_series_func<T>` generates Bernoulli-number terms for the generic high-precision series.

## Control Flow

The public overload promotes the argument type, derives an evaluation type and precision tag, normalizes the policy to avoid additional float/double promotion, and calls `detail::digamma_imp`. For fixed recognized precisions, `digamma_imp` first reflects negative arguments `x <= -1` using the digamma reflection formula and checks poles at non-positive integers. It raises a pole error for `x == 0`.

For sufficiently large positive values, it uses a precision-specific asymptotic expansion. Otherwise it applies recurrence: decrementing `x > 2` while adding reciprocal terms, incrementing `x < 1` while subtracting reciprocal terms, then evaluating the rational approximation on `[1, 2]`.

For generic precision tag `0`, the implementation chooses a large-argument limit based on `tools::digits<T>()`. It has special exact-form loops for integer and half-integer arguments, otherwise it shifts upward to the limit and evaluates the Bernoulli series with policy-controlled iteration limits and epsilon.

## Dependencies

The header depends on Boost.Math tools for configuration, type traits, rational and polynomial evaluation, promotion, series summation, big constants, and policies. It also uses Boost constants for pi, Euler's constant, and log two, plus policy error handling for pole reports and narrowing. The generic asymptotic path depends on Bernoulli-number access through `boost::math::bernoulli_b2n<T>`. GPU/NVRTC macros gate code that is not device compatible.

## Integration Points

`digamma` is a public Boost.Math special function and participates in the library's policy system for evaluation type, precision, error handling, maximum series iterations, and result narrowing. It integrates with constants and polynomial-evaluation helpers rather than owning low-level numeric primitives. Device annotations allow the recognized fixed-precision paths to be used in GPU-compatible builds, while multiprecision-only paths are excluded from NVRTC.

## Risks

Accuracy depends on correct precision-tag selection and the validity range of each approximation. Reflection near negative integers is sensitive to cancellation and pole detection through fractional remainders. The generic series can be expensive or fail convergence limits for very high precision if policy iteration bounds are too low. Rational coefficients and root splitting constants are tightly tuned; small edits can degrade low-absolute-error behavior near the positive root. Macro-gated GPU builds have a smaller implementation surface than host builds.

## Test/Build Signals

Build signals include compiling for ordinary host C++, NVRTC/GPU-compatible fixed-precision configurations, and multiprecision configurations that exercise precision tag `0`. Functional signals include pole handling at `0` and negative integers, reflection for negative non-integers, known integer and half-integer values, continuity around the positive root in `[1, 2]`, agreement with high-precision references for large arguments, and policy tests for series-iteration checks and narrowing.
