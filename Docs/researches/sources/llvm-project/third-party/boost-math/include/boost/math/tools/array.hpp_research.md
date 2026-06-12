# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/array.hpp

## Purpose
This header provides a Boost.Math-level `array` alias that maps to CUDA's device-compatible array implementation when CUDA support is enabled and to `std::array` otherwise.

## Important APIs/Data Structures
- Alias: `boost::math::array`.
- Under `BOOST_MATH_ENABLE_CUDA`, it aliases `cuda::std::array`.
- Otherwise, it aliases `std::array`.

## Control Flow
Preprocessor configuration chooses the include and alias target. There is no runtime logic.

## Dependencies
It includes `boost/math/tools/config.hpp`. CUDA builds include `<cuda/std/array>`; non-CUDA builds include `<array>`.

## Integration Points
This is a portability shim for Boost.Math code that needs array-like storage usable in GPU device contexts.

## Risks
The public alias differs by build configuration, so code depending on exact type identity may behave differently between host and CUDA builds. Availability of `<cuda/std/array>` depends on CUDA toolchain setup.

## Test/Build Signals
Build tests should compile headers with and without `BOOST_MATH_ENABLE_CUDA`. Device compilation should verify that `boost::math::array` works in CUDA kernels where ordinary `std::array` would lack device annotations.
