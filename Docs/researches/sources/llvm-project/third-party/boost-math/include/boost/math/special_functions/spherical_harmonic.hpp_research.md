# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/spherical_harmonic.hpp

## Purpose
`spherical_harmonic.hpp` computes complex spherical harmonics and their real and imaginary components for degree `n`, order `m`, polar angle `theta`, and azimuth `phi`.

## Important APIs/Data Structures
- `boost::math::spherical_harmonic(n, m, theta, phi, pol)` returns `std::complex<promoted_type>`.
- `spherical_harmonic_r` and `spherical_harmonic_i` return only the real or imaginary component.
- `detail::spherical_harmonic_prefix` computes the common normalization and associated Legendre term.
- The implementation uses `legendre_p_imp`, `tgamma_delta_ratio`, `constants::pi<T>()`, and policy-based evaluation/narrowing.

## Control Flow
The prefix returns zero when `m > n`, otherwise it computes `sin(theta)`, `cos(theta)`, the associated Legendre value, and the normalization factor. Public component functions reflect negative `m`, track phase signs, adjust odd orders when `theta` falls outside `[0, pi]`, multiply the prefix by `cos(m*phi)` or `sin(m*phi)`, and apply the sign correction. The complex overload computes both parts together and narrows them into the requested result type.

## Dependencies
The header depends on `math_fwd.hpp`, `legendre.hpp`, `tools/workaround.hpp`, and `<complex>`. It indirectly depends on Boost.Math gamma and constants utilities through the Legendre/special-function stack.

## Integration Points
This header is part of the public Boost.Math special-functions API. It integrates tightly with associated Legendre polynomial computation and Boost.Math policies for evaluation type selection and narrowing errors.

## Risks
Large `n` and `m` can stress associated Legendre and gamma-ratio accuracy or overflow/underflow. The `m > n` path returns zero, including after negative `m` is reflected only in callers; behavior for extreme negative `int m` must account for `abs(m)`. Phase handling outside the usual angular domain depends on floating modulo behavior. Narrowing from evaluation type to result type can trigger policy behavior.

## Test/Build Signals
Tests should cover `m = 0`, positive and negative `m`, `m > n`, angles inside and outside `[0, pi]`, known low-degree harmonics, and comparisons between complex and separate real/imaginary APIs. High-degree tests should watch for policy errors and precision regressions.
