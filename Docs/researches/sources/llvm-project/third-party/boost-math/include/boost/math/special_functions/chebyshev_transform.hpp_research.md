# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/chebyshev_transform.hpp

## Purpose
This header defines `chebyshev_transform<Real>`, which samples a callable on an interval, computes Chebyshev coefficients using FFTW real-to-real cosine transforms, and exposes evaluation, integration, coefficients, and derivative operations.

## Important APIs/Data Structures
- Detail specializations: `fftw_cos_transform<double>`, `float`, `long double`, and optional `__float128`.
- Public class: `chebyshev_transform<Real>`.
- Stored state: `std::vector<Real> m_coeffs`, interval endpoints `m_a`, and `m_b`.

## Control Flow
Construction validates `a < b`, starts with `n = 256`, samples the callable at Chebyshev midpoints using symmetry, runs an FFTW REDFT10 transform, and inspects trailing coefficient magnitudes. If more than ten trailing coefficients are below tolerance relative to the maximum coefficient, it truncates and returns; otherwise it doubles `n` until `max_refinements` is reached. Evaluation delegates to interval Clenshaw recurrence. Integration sums even coefficients analytically. `prime` differentiates the Clenshaw recurrence with the interval mapping factor.

## Dependencies
Direct dependencies are `<cmath>`, `<type_traits>`, constants, and `chebyshev.hpp`. The header requires `fftw3.h` when `__has_include` is available and optionally includes `quadmath.h` for `BOOST_HAS_FLOAT128`.

## Integration Points
This file is an optional, FFTW-backed approximation utility layered on `chebyshev.hpp`. Users must link the matching FFTW libraries for the selected `Real` type (`fftw`, `fftwf`, `fftwl`, or quad variants).

## Risks
The preprocessor emits an error when FFTW is unavailable under `__has_include`, making inclusion itself a build-time dependency. Constructor convergence is heuristic and may exit with full coefficients if tolerance is not reached. The trailing-coefficient scan can underflow or run too far if all coefficients are tiny relative to a zero maximum. FFTW plan creation and linking vary by platform and precision.

## Test/Build Signals
Signals include compile/link checks with FFTW, transforms of constants and low-degree polynomials, evaluation accuracy over `[a,b]`, integration against known integrals, derivative accuracy, invalid interval exceptions, and float/long-double precision-specific builds.
