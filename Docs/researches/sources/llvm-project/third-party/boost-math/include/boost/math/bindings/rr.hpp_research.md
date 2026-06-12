# Research: sources/llvm-project/third-party/boost-math/include/boost/math/bindings/rr.hpp

## Purpose
This header adapts NTL's `RR` arbitrary-precision real type to Boost.Math by wrapping it in `boost::math::ntl::RR` and supplying the arithmetic, conversion, constants, and special-function hooks Boost.Math expects.

## Important APIs/Data Structures
The core data structure is `boost::math::ntl::RR`, a wrapper around `::NTL::RR`. It exposes constructors and assignment from built-in numeric types, `value()` accessors, arithmetic operators, comparison operators, `mantissa`, `exponent`, precision/output precision controls, math free functions, stream operators, `lanczos::ntl_lanczos`, and `tools::real_cast`/numeric-limit specializations.

## Control Flow
Constructors for large integers and long doubles decompose the input into chunks using `ldexp`, `frexp`, and NTL mantissa/exponent operations. Non-member arithmetic copies the left operand and applies compound assignment. Math wrappers call corresponding NTL or Boost-compatible functions. Lanczos dispatch chooses coefficient sets based on `RR::precision()`, and Boost.Math detail code supplies high-precision digamma support.

## Dependencies
It depends on NTL (`NTL/RR.h`), Boost.Math real-cast, precision, constants, roots, fpclassify, and the local high-precision digamma/Lanczos headers.

## Integration Points
The wrapper bridges NTL's API to Boost.Math's real-number concepts. It integrates with gamma-family functions through Lanczos specialization, constants through `boost::math::constants`, and conversion through `boost::math::tools`.

## Risks
The wrapper owns conversion semantics and may throw on non-finite long-double construction. Integer decomposition has signed edge cases and compiler-warning workarounds. NTL precision is global, so tests must control precision before evaluating accuracy-sensitive operations.

## Test/Build Signals
Signals include successful compilation and linking with NTL, arithmetic/conversion tests for all constructor paths, Boost.Math special-function tests at multiple NTL precisions, stream round trips, and limit/constant checks.
