# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/engel_expansion.hpp

## Purpose

This header defines `boost::math::tools::engel_expansion`, a utility that converts a nonzero finite real value into Engel expansion digits and formats those digits for output.

## Important APIs and Data Structures

- `template<typename Real, typename Z = int64_t> class engel_expansion`.
- Constructor `engel_expansion(Real x)` computes the digit sequence.
- `const std::vector<Z>& digits() const` exposes the stored terms.
- `operator<<` prints the expansion using precision derived from `Real`.
- Private state stores the original `Real x_` and digit vector `a_`.

## Control Flow

Construction rejects non-finite values and zero. It iteratively computes `ak = ceil(1/u)`, appends it, updates the residual `u = u*ak - 1`, and accumulates an approximate reconstructed value until the residual error is within an iteration-scaled epsilon bound. A post-pass verifies that digits are non-decreasing and have not saturated the integer type.

## Dependencies

The header uses `<cmath>`, `<cstdint>`, `<vector>`, `<ostream>`, `<iomanip>`, `<limits>`, and `<stdexcept>`. It also uses `is_standalone.hpp` and conditionally Boost.Config to require C++17 `if constexpr`.

## Integration Points

It lives in `boost::math::tools` and can be used by numeric experiments, continued-expansion tooling, and diagnostic output code. Multiprecision backends are considered by the streaming precision logic through `backend().precision()` when `max_digits10` is unbounded.

## Risks

The termination bound is heuristic and explicitly notes missing formal error analysis. Narrow `Z` types can wrap or saturate. The stream operator assumes at least one digit, which is guaranteed only for successfully constructed objects.

## Test and Build Signals

Tests should cover finite nonzero inputs, exact terminating cases, irrational-like cases, non-finite rejection, zero rejection, digit monotonicity, and narrow integer overflow errors. Build signals include C++17 support and standalone versus full Boost configuration.
