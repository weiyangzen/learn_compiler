# Research: sources/llvm-project/third-party/boost-math/include/boost/math/bindings/mpfr.hpp

## Purpose
This header adapts `mpfr_class` from `gmpfrxx.h` so Boost.Math policies, constants, conversions, distributions, and selected special functions can operate on MPFR-backed arbitrary-precision values.

## Important APIs/Data Structures
It adds free functions for `fabs`, `pow`, `ldexp`, `frexp`, `fmod`, `modf`, rounding, and truncation. Inside Boost namespaces it defines `lanczos::mpfr_lanczos`, specializes `lanczos<mpfr_class, Policy>`, `constants::construction_traits`, `tools::promote_arg`, `tools::digits`, `tools::real_cast`, `max_value`, `min_value`, logarithmic limits, `epsilon`, and policy `evaluation` for GMP expressions.

## Control Flow
The file first wraps MPFR/GMP operations in free functions for ADL. Precision-sensitive Lanczos dispatch chooses `lanczos13UDT`, `lanczos22UDT`, `lanczos31UDT`, or `lanczos61UDT` based on `mpfr_class::get_dprec()`. Conversion helpers build or extract integral and floating values. Special-function sections provide MPFR-specific distribution shape constants, a high-precision digamma path, inverse-erf implementation, and Bessel `i0`/`i1` implementations.

## Dependencies
It depends on `gmpfrxx.h`, GMP/MPFR libraries, Boost.Math precision/real-cast/policy/distribution/special-function headers, and the local `big_digamma` and `big_lanczos` detail headers.

## Integration Points
Including this header makes `mpfr_class` a first-class Boost.Math real type through traits and overloads. It also blocks some implicit conversions through `std::is_convertible` specializations for problematic types.

## Risks
The header specializes standard traits, depends on non-standard `gmpfrxx`, and uses static cached limit values. Some conversions truncate through MPFR APIs and may overflow silently depending on source value. `log_min_value` appears initialized from `max_value`, so limit behavior deserves focused tests.

## Test/Build Signals
Signals include compiling with GMP/MPFR/gmpfrxx installed, Boost.Math special-function tests using `mpfr_class`, precision-threshold Lanczos coverage, and conversion/limit tests for `tools::real_cast`, `epsilon`, min/max, and rounding APIs.
