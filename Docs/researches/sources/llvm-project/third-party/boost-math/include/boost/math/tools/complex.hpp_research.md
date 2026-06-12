# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/complex.hpp

## Purpose
This header centralizes Boost.Math handling of complex-like types and integer/scalar helper types. It allows the same higher-level numerical code to work with host `std::complex` and CUDA `cuda::std::complex`.

## Important APIs/Data Structures
`boost::math::complex<T>` aliases either `std::complex<T>` or `cuda::std::complex<T>`. `tools::is_complex_type<T>` detects types with `real()` and `imag()` members through `void_t`. `integer_scalar_type<T>`, `unsigned_scalar_type<T>`, and `scalar_type<T>` choose `int`, `unsigned`, or `T` for ordinary scalar types, and `T::value_type` for detected complex types.

## Control Flow
Preprocessor selection first checks `BOOST_MATH_ENABLE_CUDA`. CUDA builds include CUDA standard-library headers and use CUDA detection expressions; host builds include `<utility>` and `<complex>` and use `std::declval`. Type traits are resolved at compile time through partial specialization.

## Dependencies
The file depends on `boost/math/tools/config.hpp` for CUDA feature macros and `boost/math/tools/is_detected.hpp` for `void_t`. It uses either standard or CUDA `<complex>` and `<utility>`.

## Integration Points
This header is used by Boost.Math algorithms that need to write integer literals or scalar operations that interoperate with complex input without overloading every call path.

## Risks
Detection is structural, so any type exposing `real()` and `imag()` is treated as complex even if it lacks compatible arithmetic or `value_type`. CUDA and host paths are distinct and may diverge when CUDA standard library support changes.

## Test/Build Signals
Compile-time trait checks should cover `float`, `double`, `std::complex<double>`, custom real/imag types, and CUDA builds when available. ABI-sensitive tests should verify that `boost::math::complex<T>` resolves to the expected backend type.
