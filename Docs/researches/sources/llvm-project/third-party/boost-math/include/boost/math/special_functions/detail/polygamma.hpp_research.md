# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/polygamma.hpp

## Purpose
Implements the detail-layer polygamma function of integer order `n` at real argument `x`. It handles near-zero, transition, infinity, special points, and negative-argument reflection cases.

## Important APIs/Data Structures
- `polygamma_nearzero` evaluates leading singular behavior and protected finite corrections near zero.
- `polygamma_atinfinityplus` computes the asymptotic Bernoulli expansion for large positive `x`.
- `polygamma_attransitionplus` shifts `x` forward by recurrence until the asymptotic region is safe.
- `poly_cot_pi` and `poly_cot_pi_power_table` support reflection formulas for negative non-integer `x`.
- `polygamma_imp` is the main dispatcher used by public polygamma wrappers.
- A thread-protected cache/table stores polynomial reflection coefficients when `BOOST_MATH_HAS_THREADS` is enabled.

## Control Flow
- `polygamma_imp` rejects negative orders, handles negative integer poles, and reflects negative non-integer inputs using `poly_cot_pi`.
- For positive `x`, it chooses near-zero singular evaluation, asymptotic-at-infinity evaluation, closed forms at `x == 1` and `x == 0.5`, or recurrence-to-transition evaluation.
- The asymptotic path sums Bernoulli terms until relative change falls below policy epsilon or max series iterations is exceeded.
- The transition path accumulates recurrence terms while shifting to a larger argument, then adds the asymptotic tail.
- Reflection constructs derivatives of cotangent powers up to supported order, including overflow checks for sine zeros and exponential scale factors.

## Dependencies
- Includes standard `<cmath>`, `<limits>`, `<string>`, optional `<mutex>`, and Boost policies.
- Uses Boost Bernoulli numbers, zeta, digamma support, trigonometric helpers `sin_pi`/`cos_pi`, power helpers, truncation, factorial, `lgamma`, and polynomial evaluation utilities.
- Relies on policy epsilon, max-series-iteration, pole, domain, overflow, and evaluation-error handling.

## Integration Points
- Serves the public Boost.Math `polygamma` implementation after argument promotion and policy selection.
- Shares Bernoulli/zeta/digamma infrastructure with other special functions and uses the same policy-based error reporting conventions.
- The reflection helper links positive-side evaluation to negative non-integer arguments through the standard polygamma reflection identity.

## Risks
- High orders can overflow factorial/gamma scaling or exceed the reflection coefficient table's practical limits.
- Series convergence depends on policy max iterations; tight policies or difficult arguments can raise evaluation errors.
- Reflection near negative integers is numerically sensitive because `sin(pi*x)` approaches zero and the cotangent derivatives blow up.
- The coefficient cache must remain thread-safe when enabled and deterministic when thread support is absent.

## Test/Build Signals
- Tests should cover `n == 0` digamma-equivalent behavior, higher orders, `x == 1`, `x == 0.5`, near-zero positive arguments, large `x`, negative non-integers, and negative integer poles.
- Build coverage should include thread and no-thread configurations plus platforms without `long long` support.
- Convergence tests should exercise max-series-iteration policy failures and overflow policy behavior for large `n`.
