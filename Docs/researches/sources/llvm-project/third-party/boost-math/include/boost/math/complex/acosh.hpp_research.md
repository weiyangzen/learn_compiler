# Research: sources/llvm-project/third-party/boost-math/include/boost/math/complex/acosh.hpp

## Purpose
Implements deprecated `boost::math::acosh(std::complex<T>)` as a thin wrapper around complex arccosine.

## Important APIs/Data Structures
The public API is `acosh(const std::complex<T>&)`. It computes `result = boost::math::acos(z)` and converts by multiplying by `i` or `-i` using detail helpers so the real part is non-negative and C99-compatible.

## Control Flow
After computing acos, it checks whether the imaginary component is not NaN and has a sign bit. Negative imaginary results are multiplied by `i`; all other cases are multiplied by `-i`.

## Dependencies
Includes `complex/details.hpp` and `complex/acos.hpp`. Uses detail `mult_i` and `mult_minus_i`, plus Boost `isnan` and `signbit`.

## Integration Points
Exposed by `boost/math/complex.hpp` as part of the deprecated complex compatibility layer.

## Risks
Correctness relies entirely on `acos` branch behavior and sign handling. The include guard check names `BOOST_MATH_COMPLEX_ATANH_INCLUDED` before including `acos.hpp`, which is unusual and should be treated carefully if refactoring.

## Test/Build Signals
Tests should verify branch selection, non-negative real part, NaN handling in the intermediate imaginary part, infinities, and consistency with `std::acosh` where available.
