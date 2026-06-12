# Research: sources/llvm-project/third-party/boost-math/include/boost/math/complex/acos.hpp

## Purpose
Implements deprecated `boost::math::acos(std::complex<T>)` using the Hull, Fairgrieve, and Tang algorithm for complex arccosine with explicit special-case handling.

## Important APIs/Data Structures
The public API is a template returning `std::complex<T>`. Constants include `one`, `half`, crossover thresholds, `pi`, `half_pi`, `quarter_pi`, and `ln_two`. The implementation uses real/imaginary magnitudes and later restores signs.

## Control Flow
It first handles infinities and NaNs according to C99-style cases. For regular finite inputs, real numbers with `|x| <= 1` return directly through `std::acos`. Other values choose a "safe area" formula or exception-handling formulas that avoid overflow/underflow, then adjust signs based on the original quadrant.

## Dependencies
Includes `complex/details.hpp`, `boost/math/special_functions/log1p.hpp`, and Boost assertions. It depends on Boost constants, `isinf`, `isnan`, `signbit`, and `changesign` through details.

## Integration Points
Used directly by the aggregate complex header and by `acosh.hpp`, which expresses acosh in terms of acos and multiplication by `i`.

## Risks
The algorithm has many numeric branches and historical ticket-specific deviations. Branch-cut sign behavior, NaN propagation, and overflow avoidance are sensitive to `signbit` and platform math behavior.

## Test/Build Signals
Tests should cover finite quadrants, real interval `[-1, 1]`, huge/small values, infinities, NaNs, signed zeros, and identities with `cos(acos(z))` within tolerance. Deprecation warnings are expected.
