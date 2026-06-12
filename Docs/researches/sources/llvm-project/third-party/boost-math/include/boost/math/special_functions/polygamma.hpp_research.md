# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/polygamma.hpp

## Purpose

This header provides the public Boost.Math `polygamma(n, x)` wrapper. It handles low-order aliases to digamma and trigamma, sets up policy/evaluation types, and delegates the general implementation to `detail/polygamma.hpp`.

## Important APIs/Data Structures

- `template<class T, class Policy> tools::promote_args<T>::type polygamma(int n, T x, const Policy& pol)` is the policy-aware public entry.
- `template<class T> tools::promote_args<T>::type polygamma(int n, T x)` uses the default policy.
- The function uses `result_type`, `value_type`, and `forwarding_policy` typedefs to manage promotion, evaluation precision, and normalized policy forwarding.
- No custom runtime data structures are defined in this header.

## Control Flow

The policy-aware overload first special-cases `n == 0` to `digamma(x, pol)` and `n == 1` to `trigamma(x, pol)`. It then installs `BOOST_FPU_EXCEPTION_GUARD`, determines promoted result and evaluation types, normalizes the policy by disabling float/double promotion for the forwarded call and resetting unused policies, calls `detail::polygamma_imp(n, static_cast<value_type>(x), forwarding_policy())`, and checked-narrows back to the public result type.

## Dependencies

The header includes `factorials.hpp`, `detail/polygamma.hpp`, and `trigamma.hpp`. Through those and Boost.Math common headers it depends on `digamma`, `trigamma`, policy normalization, promotion, checked narrowing, and FPU exception guard support.

## Integration Points

`math_fwd.hpp` declares both public `polygamma` overloads and policy macro wrappers. This header is the bridge from the public API to the implementation in `special_functions/detail/polygamma.hpp`, and it reuses the more specialized digamma/trigamma implementations for the first two orders.

## Risks

Most mathematical domain and convergence behavior lives in `detail::polygamma_imp`, not this file, so changes here mainly risk policy forwarding, type promotion, or bypassing the optimized low-order paths. The order `n` is an `int`, so negative-order handling is delegated to the detail implementation after the `0` and `1` checks. The closing include-guard comment names Bernoulli rather than polygamma, which is harmless but confusing.

## Test/Build Signals

Tests should verify `polygamma(0, x)` matches `digamma`, `polygamma(1, x)` matches `trigamma`, higher orders call the detail implementation accurately, negative orders follow documented error behavior, and custom policies affect narrowing/evaluation as expected. Build checks should compile this header with only its declared dependencies and instantiate several numeric types.
