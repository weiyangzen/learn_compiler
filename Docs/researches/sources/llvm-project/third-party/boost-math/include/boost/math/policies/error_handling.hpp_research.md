# Research: sources/llvm-project/third-party/boost-math/include/boost/math/policies/error_handling.hpp

## Purpose

This header implements Boost.Math policy-driven error handling. It maps policy tags from `policy.hpp` to concrete behavior for domain, pole, overflow, underflow, denormal, evaluation, rounding, and indeterminate-result errors. Depending on policy and build configuration, handlers throw exceptions, set `errno`, return fallback numeric values, or delegate to user-provided functions.

## Important APIs/Data Structures

- `boost::math::evaluation_error` and `boost::math::rounding_error` are exception types when exceptions are enabled; they degrade to empty classes when exceptions are disabled.
- User hook declarations include `user_domain_error`, `user_pole_error`, `user_overflow_error`, `user_underflow_error`, `user_denorm_error`, `user_evaluation_error`, `user_rounding_error`, and `user_indeterminate_result_error`.
- `policies::detail::raise_*` overloads implement behavior for specific policy tags such as `throw_on_error`, `ignore_error`, `errno_on_error`, and `user_error`.
- Public `policies::raise_*` wrappers select the relevant `Policy::*_error_type` and supply default messages.
- `checked_narrowing_cast<R, Policy>` converts values while applying overflow, underflow, and denormal checks according to policy.
- `check_series_iterations` and `check_root_iterations` raise evaluation errors when iteration counters reach policy limits.

## Control Flow

For non-NVRTC builds, the file first defines formatting helpers for diagnostic text. `raise_error` builds exception messages by substituting function type placeholders and argument values into strings, then throws through `BOOST_MATH_THROW_EXCEPTION`.

Each error category has a family of overloads keyed by the policy tag. `throw_on_error` paths throw a category-appropriate exception unless exceptions are disabled, in which case the code uses a static assertion. `ignore_error` paths return category-specific fallback values such as NaN, infinity, zero, the original denormal value, or an input result. `errno_on_error` paths set `EDOM` or `ERANGE` before returning the same fallback values. `user_error` paths call the corresponding user hook.

The public wrappers compute the policy tag from the passed policy type and forward to the detailed overload. Narrowing conversion checks are layered on top: overflow, underflow, and denormal checks can intercept conversion and return policy-selected fallback values; otherwise the code performs `static_cast<R>(val)`. The iteration check helpers compare counters to policy limits and use evaluation-error handling on excess.

For `BOOST_MATH_HAS_NVRTC`, the header provides a reduced implementation that effectively ignores errors with GPU-friendly constexpr/noexcept fallbacks and avoids host exception machinery.

## Dependencies

This file depends directly on `boost/math/policies/policy.hpp` for policy tags, policy member typedefs, `is_noexcept_error_policy`, and iteration-limit accessors. It also uses Boost.Math config, numeric limits, precision, tuple, type traits, throw support, and standard headers for `errno`, math, complex values, integer widths, strings, streams, formatting, RTTI, and exceptions.

## Integration Points

Math functions integrate by calling the public `boost::math::policies::raise_*` wrappers with their function name, message, relevant value, and policy object. Distribution and special-function code can use `checked_narrowing_cast` when converting intermediate results to a target type. Long-running series and root algorithms integrate through `check_series_iterations` and `check_root_iterations`. Applications that select `user_error` policies must define the declared `user_*` functions with matching signatures.

## Risks

- `throw_on_error` is incompatible with `BOOST_MATH_NO_EXCEPTIONS`; accidental combinations fail at compile time through static assertions.
- `user_error` declarations are only forward declarations here, so missing user definitions become link-time failures when selected and instantiated.
- Some ignore/errno fallbacks are intentionally best-effort, such as returning NaN, infinity, zero, or a saturated rounding target; callers must not treat them as mathematically valid results.
- `errno` behavior is global-thread state on conforming platforms but still creates implicit side effects that tests and callers must clear or inspect carefully.
- Formatting and type-name substitution depend on RTTI unless `BOOST_MATH_NO_RTTI` is set, changing diagnostic message content across builds.
- The NVRTC branch has different behavior from host builds: it avoids exceptions and detailed checking, so GPU builds may not surface errors the same way as CPU builds.

## Test/Build Signals

Coverage should instantiate each public `raise_*` wrapper under `throw_on_error`, `ignore_error`, `errno_on_error`, and `user_error` policies where applicable. Builds should include exception-enabled and `BOOST_MATH_NO_EXCEPTIONS` configurations, RTTI/no-RTTI configurations if supported, and GPU/NVRTC paths when available. Runtime tests should assert thrown exception categories and messages, `errno` values, fallback return values, user hook dispatch, `checked_narrowing_cast` saturation/underflow behavior, and iteration-limit error dispatch.
