# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_jy_series.hpp

## Purpose
This header provides small-argument series helpers for `J_v(x)`, `Y_v(x)`, and integer-order `Y_n(x)`. These helpers are selected when recurrences or Temme/continued-fraction paths would be inefficient or inaccurate near zero.

## Important APIs/Data Structures
APIs include `bessel_j_small_z_series`, `bessel_y_small_z_series`, and `bessel_yn_small_z`. Summation functors `bessel_j_small_z_series_term`, `bessel_y_small_z_series_term_a`, and `_term_b` encapsulate the power-series term recurrence for `tools::sum_series`. `bessel_y_small_z_series` also returns a scale through `T* pscale`.

## Control Flow
The J path computes `(x/2)^v / gamma(v+1)`, falling back to log gamma for large order, then sums a simple alternating series. The Y fractional path computes a dominant gamma term, optionally in log space, sums one series, then subtracts a reflected gamma/cosine contribution from a second series. The integer Y path special-cases `n == 0`, `1`, and `2`, then uses factorial and `(z/2)^n` for higher orders with scaling to avoid overflow.

## Dependencies
The header explicitly includes Boost config, assertions, and integer types. It relies on surrounding Boost.Math headers for gamma, factorial, constants, `cos_pi`, policy functions, and tools helpers.

## Integration Points
`bessel_jn.hpp`, `bessel_yn.hpp`, and `bessel_jy.hpp` call these helpers in small-argument branches. They are part of the central implementation path for both integer and fractional real-order Bessel functions.

## Risks
The Y series can suffer catastrophic cancellation when its two components are similar. Integer `Y_n` assumes `z < epsilon` and `n >= 0`; misuse outside that range breaks the approximation. Scaling logic must remain paired with callers' overflow checks.

## Test/Build Signals
Tests should hit small `x` branches from both integer and fractional callers, exercise `n == 0/1/2/>2`, verify scale outputs, and compare against high-precision references for cancellation-prone non-integer orders.
