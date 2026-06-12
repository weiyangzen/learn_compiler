# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/random_vector.hpp

## Purpose

This header provides small helpers for generating random vectors of floating-point or integral values for tests, examples, or numerical experiments.

## Important APIs and Data Structures

- `generate_random_vector<T>(size, seed)` for floating-point types, using a standard normal distribution.
- `generate_random_uniform_vector<T>(size, seed, lower_bound, upper_bound)` for floating-point uniform values.
- `generate_random_vector<T>(size, seed, mean, stddev)` for floating-point normal values with parameters.
- `generate_random_vector<T>(size, seed)` for integral types, using a uniform integer distribution.
- All functions return `std::vector<T>`.

## Control Flow

Each function replaces seed `0` with entropy from `std::random_device`; otherwise it uses the provided deterministic seed. It allocates a vector of the requested size, constructs a Mersenne Twister engine, samples the selected distribution once per element, and returns the filled vector.

## Dependencies

The header includes `<cstddef>`, `<random>`, `<type_traits>`, and `<vector>`. The integral overload also uses numeric limits through the standard library environment.

## Integration Points

The functions live under `boost::math` and can be used by Boost.Math tests or sample code that needs reproducible random inputs without pulling in a larger random-data framework.

## Risks

Seed `0` is intentionally nondeterministic, which can make tests non-reproducible. Floating overloads use different engine widths in different functions (`mt19937_64` versus `mt19937`). Integral generation limits the range to half of the numeric range to reduce overflow risk in consumers.

## Test and Build Signals

Tests should verify vector size, deterministic output for fixed nonzero seeds, bounds for uniform floating output, approximate distribution sanity, and integral range limits. Build signals include SFINAE selection for floating versus integral `T`.
