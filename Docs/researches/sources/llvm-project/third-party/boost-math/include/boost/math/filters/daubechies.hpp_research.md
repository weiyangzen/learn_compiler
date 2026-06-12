# Research: sources/llvm-project/third-party/boost-math/include/boost/math/filters/daubechies.hpp

## Purpose
Provides compile-time Daubechies scaling and wavelet filter coefficients for orders `p` in the implemented range.

## Important APIs/Data Structures
`daubechies_scaling_filter<Real, p>()` returns `std::array<Real, 2*p>` of low-pass coefficients. `daubechies_wavelet_filter<Real, p>()` derives the high-pass wavelet filter by reversing and alternating signs from the scaling filter.

## Control Flow
The scaling-filter function is a chain of `if constexpr` cases for supported `p` values and returns high-precision constants through `BOOST_MATH_BIG_CONSTANT`. The wavelet-filter function obtains `h`, fills even and odd positions in a new array from opposite ends of `h`, and returns the completed quadrature mirror filter.

## Dependencies
Uses `<array>`, `<limits>`, Boost big constants, standalone-detection support, and Boost config macros. Direct include scan for this 100-line file: `#include <array>`, `#include <limits>`, `#include <boost/math/tools/big_constant.hpp>`, `#include <boost/math/tools/is_standalone.hpp>`, `#include <boost/config.hpp>`

## Integration Points
This is a header-only filter coefficient provider for Boost.Math wavelet or signal-processing callers. It does not depend on the interpolator detail classes but shares the third-party Boost.Math include tree.

## Risks
Unsupported `p` values rely on the template body failing to return a value, so diagnostics may be compiler-specific. Coefficient accuracy is tied to `Real` precision and the big-constant macro expansion.

## Test/Build Signals
Compile-time tests should instantiate all supported `p` values and verify array sizes. Numerical tests should check orthogonality-style sums, coefficient normalization, and the alternating reverse relationship between scaling and wavelet filters.
