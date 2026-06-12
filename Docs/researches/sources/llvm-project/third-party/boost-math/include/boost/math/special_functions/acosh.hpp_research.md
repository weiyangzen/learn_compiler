# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/acosh.hpp

## Purpose

This header implements Boost.Math's inverse hyperbolic cosine function `acosh`. It provides policy-aware and default-policy overloads with numerical branches tuned for values near one, moderate values, and very large values.

## Important APIs/Data Structures

- `detail::acosh_imp<T, Policy>(T x, const Policy& pol)` performs the actual computation.
- `boost::math::acosh(T x, const Policy&)` promotes/evaluates the argument under Boost policies and returns the promoted result type.
- `boost::math::acosh(T x)` uses the default `policies::policy<>`.
- Policy normalization disables float/double promotion and uses checked narrowing back to the promoted result type.

## Control Flow

`acosh_imp` first rejects `x < 1` and NaN inputs through `raise_domain_error`. For values sufficiently away from one (`x - 1 >= root_epsilon<T>()`), it uses `log(x) + ln_two` for very large `x`, `log1p(y + sqrt(y*y + 2*y))` for `x < 1.5`, and the standard `log(x + sqrt(x*x - 1))` otherwise. Very near one, it uses a Taylor expansion in `y = x - 1`: `sqrt(2*y) * (1 - y/12 + 3*y*y/160)`.

## Dependencies

The header includes `<cmath>`, Boost precision tools, policy error handling, special-function forward declarations, `log1p`, constants, and floating-point classification.

## Integration Points

The function integrates with Boost.Math's policy system for domain errors, evaluation type selection, and checked narrowing. It is also included by the umbrella `special_functions.hpp`, making it part of the broad public special-function surface.

## Risks

Branch thresholds around `root_epsilon` and `1.5` are precision-sensitive and protect against cancellation near one. Very large values rely on the asymptotic `log(x) + ln_two`; changing the threshold can affect overflow avoidance. The public policy overload ignores the concrete policy object value and uses a normalized forwarding policy type, so policy behavior depends on type-level configuration.

## Test/Build Signals

Tests should cover domain errors for `x < 1` and NaN, exact/near behavior at `x == 1`, near-one accuracy, moderate values, very large finite values, and promoted argument types. Build coverage should include custom policy configurations and umbrella inclusion through `special_functions.hpp`.
