# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/minima.hpp

## Purpose

This header implements Brent's one-dimensional minimization algorithm for Boost.Math, returning the estimated minimizer and function value over a bounded interval.

## Important APIs and Data Structures

- `brent_find_minima(F f, T min, T max, int bits, boost::math::uintmax_t& max_iter)`.
- Convenience overload `brent_find_minima(F f, T min, T max, int digits)`.
- The result type is `boost::math::pair<T, T>`, containing `(x, f(x))`.

## Control Flow

The algorithm caps requested precision to half the policy digit count, computes a tolerance, initializes the best and auxiliary points at `max`, then iterates while budget remains. Each iteration attempts a parabolic step when recent movement is large enough and falls back to a golden-section step when the parabola is unsuitable. It updates the bracketing interval and best/second/third points based on the new function value.

## Dependencies

The header includes Boost.Math config, integer types, tuple/pair support, numeric limits, precision helpers, utility helpers, and policy digits.

## Integration Points

Boost.Math users and algorithms can call this as a generic scalar minimizer. The function object `F` is only required to be callable with `T`, and noexcept is conditionally propagated for floating types and non-GPU host builds.

## Risks

The method assumes a suitable bracket and reasonably smooth unimodal behavior. Poor `max_iter` budgets can stop early. Function exceptions or NaNs can disrupt ordering. The precision cap intentionally limits over-requested accuracy.

## Test and Build Signals

Tests should minimize known convex functions, exercise small iteration budgets, verify `max_iter` accounting, and check endpoint/bracket behavior. Build signals include compilation with custom function objects, floating types, policies, and GPU-annotated paths.
