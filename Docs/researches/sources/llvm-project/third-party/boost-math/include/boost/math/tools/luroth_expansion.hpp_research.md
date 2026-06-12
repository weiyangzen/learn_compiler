# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/luroth_expansion.hpp

## Purpose

This header defines `boost::math::tools::luroth_expansion`, a utility that converts finite real values into Luroth expansion digits and can compute a geometric mean over non-integer digits.

## Important APIs and Data Structures

- `template<typename Real, typename Z = int64_t> class luroth_expansion`.
- Constructor `luroth_expansion(Real x)` computes the digit vector.
- `digits()` returns `const std::vector<Z>&`.
- `digit_geometric_mean()` summarizes digits after the integer part.
- `operator<<` prints the representation in `((integer; digits...))` form.

## Control Flow

Construction rejects non-finite inputs, stores `floor(x)` as the first digit, and returns immediately for exact integers. Otherwise it iterates on the fractional residual, computing `floor(1/x)`, appending a digit, updating an approximate reconstruction and product term, and stopping when the epsilon-scaled error bound is met. A final pass rejects nonpositive non-integer digits.

## Dependencies

The header uses vector, ostream, iomanip, cmath, limits, cstdint, and stdexcept facilities. It includes `is_standalone.hpp` and conditionally Boost.Config for C++17 requirements.

## Integration Points

The class is a Boost.Math tools utility for number-representation experiments and diagnostics. It supports multiprecision-style precision reporting in the stream operator when `max_digits10` is unbounded.

## Risks

The convergence bound is heuristic. Narrow integer digit types can overflow before validation catches a meaningful error. `digit_geometric_mean()` returns NaN for expansions containing only the integer part.

## Test and Build Signals

Tests should cover exact integers, rational fractional cases, invalid non-finite input, positive digit validation, geometric mean behavior, and stream formatting. Build signals include C++17 support and standalone/full Boost modes.
