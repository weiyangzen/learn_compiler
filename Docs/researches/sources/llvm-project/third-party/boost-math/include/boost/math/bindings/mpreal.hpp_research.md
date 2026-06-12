# Research: sources/llvm-project/third-party/boost-math/include/boost/math/bindings/mpreal.hpp

## Purpose
This header adapts `mpfr::mpreal` from `mpreal.h` for Boost.Math use. It provides arithmetic/comparison interoperability with built-in types, Boost.Math trait specializations, and selected high-precision special-function implementations.

## Important APIs/Data Structures
In namespace `mpfr`, it defines mixed operators between `mpreal` and arbitrary `T`, plus wrappers for `ldexp`, `frexp`, optional `fmod`, `modf`, rounding, and truncation. In Boost.Math it defines `lanczos::mpreal_lanczos`, specializes `lanczos<mpfr::mpreal, Policy>`, implements `tools::digits`, `tools::real_cast`, numeric limit helpers, distribution constants, and detail implementations for digamma, inverse erf, and Bessel functions.

## Control Flow
Mixed operators convert the non-`mpreal` operand to `mpreal`. Lanczos dispatch uses `mpreal::get_default_prec()` and chooses progressively larger coefficient sets. Conversion helpers use mpreal conversion methods or string/lexical conversion where needed. Special-function paths mirror the MPFR binding and delegate high-precision rational approximations to `big_digamma`/`big_lanczos`.

## Dependencies
It depends on `mpreal.h`, MPFR/GMP, Boost.Math precision, real-cast, policy, distribution forward declarations, math forward declarations, config, and the local high-precision detail headers. Non-standalone builds also include `boost/lexical_cast.hpp`.

## Integration Points
The traits and overloads let Boost.Math templates promote, evaluate, convert, and compute constants for `mpfr::mpreal`. Distribution skewness/kurtosis overloads provide closed constants for `mpreal` distributions.

## Risks
Broad templated mixed operators can affect overload resolution. Default precision is global/static, so behavior can change with external precision settings. Standalone mode rejects some distribution constants via `static_assert`. Optional `fmod` depends on MPFR version.

## Test/Build Signals
Signals include compiling with `mpreal.h`, exercising mixed arithmetic overloads, Boost.Math special functions at multiple default precisions, and tests for rounding/truncation and distribution constants in standalone and non-standalone configurations.
