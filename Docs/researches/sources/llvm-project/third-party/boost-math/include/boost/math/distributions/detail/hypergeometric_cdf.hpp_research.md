# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/detail/hypergeometric_cdf.hpp

## Purpose
This detail header implements CDF and complement CDF accumulation for the hypergeometric distribution. It chooses a summation direction around the mode to reduce work and improve numerical stability.

## Important APIs/Data Structures
The main implementation is `hypergeometric_cdf_imp<T, Policy>(x, r, n, N, invert, pol)`. The public wrapper `hypergeometric_cdf<T, Policy>` promotes evaluation type, normalizes policy, clamps the result into `[0,1]`, and narrows back to the result type.

There are no persistent data structures; all state is local summation state.

## Control Flow
The implementation computes the distribution mode. If `x` is below the mode, it starts at `pdf(x)` and walks downward using a recurrence ratio until additional terms are negligible or the lower support limit is reached. If `x` is at or above the mode, it flips the inversion flag, starts above `x`, and accumulates the upper tail toward the upper support limit. At the end it applies `1 - result` if the current inversion flag asks for the opposite tail.

## Dependencies
The header depends on policy error handling, `hypergeometric_pdf.hpp`, standard integer types, Boost numeric tools, and instrumentation macros when enabled.

## Integration Points
This file is used by the hypergeometric distribution implementation to provide lower and upper tail probabilities. It shares PDF recurrence relationships with `hypergeometric_pdf.hpp` and complement behavior with public distribution wrappers.

## Risks
The recurrence uses integer parameters but evaluates in floating point; extreme parameter combinations can accumulate roundoff or terminate early if the epsilon threshold is too aggressive. Tail inversion logic is subtle because the function may flip `invert` internally depending on summation direction.

## Test/Build Signals
Tests should compare lower and upper tails against direct sums for small parameters, exercise values below, at, and above the mode, and cover boundary support values. Build signals include promoted evaluation type narrowing and no missing dependency on the PDF helper.
