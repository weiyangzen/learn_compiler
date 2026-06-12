# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/quartic_roots.hpp

## Purpose

This header solves quartic equations and returns the real roots in a fixed four-element array, using NaN entries for missing real roots.

## Important APIs and Data Structures

- `quartic_roots<Real>(Real a, Real b, Real c, Real d, Real e)` solves `a*x^4 + b*x^3 + c*x^2 + d*x + e = 0`.
- `detail::polish_and_sort` applies one Halley correction and sorts roots.
- `detail::comparator` sorts finite roots before NaNs.
- The return type is `std::array<Real, 4>`.

## Control Flow

The solver first handles degenerate cubic input when `a` is tiny and a zero constant term when `e` is tiny. It normalizes to a monic quartic, depresses it with `x = y - A/4`, handles cubic-reducible and biquadratic cases, then solves a resolvent cubic to split the depressed quartic into two quadratics. Final roots are shifted back, polished, and sorted.

## Dependencies

The header includes `<array>`, `<cmath>`, and `boost/math/tools/cubic_roots.hpp`, which also supplies quadratic-root support used here.

## Integration Points

It is a public `boost::math::tools` utility for applications such as ray-intersection code where only real roots matter. It composes with Boost.Math cubic and quadratic solvers.

## Risks

Thresholds based on `numeric_limits<Real>::min()` may not capture all near-degenerate numerical cases. Halley polishing skips tiny denominators but still operates on NaNs. Multiple roots and ill-conditioned quartics can reduce accuracy.

## Test and Build Signals

Tests should cover four real roots, two real roots, no real roots, repeated roots, degenerate cubic/quadratic-like cases, zero constant term, and NaN ordering. Build signals include structured binding support in the included language mode.
