# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/numeric_limits.hpp

## Purpose

This header defines `boost::math::numeric_limits`, a wrapper around `std::numeric_limits` with GPU-compatible specializations where the standard library lacks device annotations or is unavailable under NVRTC.

## Important APIs and Data Structures

- Primary template `numeric_limits<T>` derives from `std::numeric_limits<T>` outside NVRTC.
- GPU specializations provide constants and functions for `float`, `double`, integral types, and `bool`.
- Member functions mirror standard limits: `min`, `max`, `lowest`, `epsilon`, `round_error`, `infinity`, `quiet_NaN`, `signaling_NaN`, and `denorm_min`.

## Control Flow

Preprocessor branches separate normal host builds, GPU builds, and NVRTC builds. In normal builds, the wrapper delegates to the standard library. In GPU-related paths, explicit constexpr data and `BOOST_MATH_GPU_ENABLED` member functions replace standard calls.

## Dependencies

The header includes Boost.Math config and, outside NVRTC, `<type_traits>`, `<limits>`, `<climits>`, and `<cfloat>`.

## Integration Points

Many Boost.Math tools use this wrapper instead of `std::numeric_limits` so the same code can compile for host and selected device targets. Precision and algorithm headers rely on its standard-compatible surface.

## Risks

Manual numeric constants must match platform assumptions. NVRTC fallback values are documented as best-effort GCC-like values, so exotic platforms can differ. Missing specializations for user-defined numeric types still require external customization.

## Test and Build Signals

Tests should compare wrapper values with `std::numeric_limits` on host builds, instantiate GPU-decorated functions, and verify NVRTC compilation where supported. Integer specializations should be checked for signedness, bounds, and non-floating sentinel values.
