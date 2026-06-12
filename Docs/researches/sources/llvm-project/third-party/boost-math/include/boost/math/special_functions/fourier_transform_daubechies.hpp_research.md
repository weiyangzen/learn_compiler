# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/fourier_transform_daubechies.hpp

## Purpose
This header evaluates numerical approximations to the Fourier transforms of Daubechies scaling functions and wavelets for 1 through 10 vanishing moments. It is aimed at practical numerical wavelet work rather than strict correctly-rounded special-function evaluation.

## Important APIs/Data Structures
- `detail::ft_daubechies_scaling_polynomial_coefficients<Real, N>()` returns compile-time coefficient arrays for `N` in `[1, 10]`.
- `fourier_transform_daubechies_scaling<Real, p>(Real omega)` returns `std::complex<Real>`.
- `fourier_transform_daubechies_wavelet<Real, p>(Real omega)` derives the wavelet transform from the scaling transform and filter polynomial.
- Coefficients use `BOOST_MATH_BIG_CONSTANT` and are evaluated with `boost::math::tools::evaluate_polynomial_estrin`.

## Control Flow
The scaling transform promotes `float` calls to `double`, special-cases `omega == 0`, and returns complex zero for extremely large frequencies to avoid NaNs from the product. For normal inputs it builds an infinite-product approximation: repeatedly evaluates the scaling polynomial at `exp(i * xi)`, halves `xi`, and stops when `abs(xi)` reaches machine epsilon. It then multiplies by a complex prefactor `(1 - exp(-i omega)) / (i omega)` raised to `p`. The wavelet transform evaluates the scaling transform at `omega / 2`, builds the conjugated filter value, applies the phase factor, and returns the product.

## Dependencies
The implementation uses `<array>`, `<complex>`, `<cmath>`, `<limits>`, Boost.Math constants, big constants, and Estrin polynomial evaluation. It has no runtime state.

## Integration Points
The APIs live in `boost::math` and are template-only. They integrate with Boost's high-precision constant machinery and can be used by clients that already work with Boost.Math real types and `std::complex`.

## Risks
Only 1 to 10 vanishing moments are supported by `static_assert`. The comments explicitly state that ULP-level accuracy is not guaranteed. The termination criterion depends on epsilon and may be slow for high-precision types. The large-frequency zero threshold is heuristic.

## Test/Build Signals
Tests should instantiate `float`, `double`, and a multiprecision type for several `p` values, verify the `omega == 0` scaling value, check finite outputs for representative positive and negative frequencies, and ensure unsupported `p` values fail at compile time.
