# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/trunc.hpp

## Purpose
`trunc.hpp` implements truncation toward zero and integer conversion helpers with Boost.Math policy handling. It also provides reduced CUDA NVRTC implementations.

## Important APIs/Data Structures
- `boost::math::trunc(v, pol)` and `trunc(v)` return the promoted value truncated toward zero.
- `itrunc`, `ltrunc`, and `lltrunc` return `int`, `long`, and `long long`.
- `iconvert`, `lconvert`, and `llconvert` either static-cast constructible types or fall back to truncation helpers.
- Deprecated `llconvertert` remains as an alias-like compatibility function.
- `detail::trunc` dispatches on `detail::is_integer_for_rounding<T>`.

## Control Flow
For non-integer-like values, `trunc` rejects non-finite input through `raise_rounding_error`, then returns `floor(v)` for nonnegative values and `ceil(v)` for negative values. Integer-like inputs return unchanged. Integer-returning helpers truncate first, check the result against `2^digits` for the target integer type, and raise a rounding error if out of range. Conversion helpers select direct cast or truncation using Boost type-trait SFINAE.

## Dependencies
The header depends on Boost.Math config, type traits, numeric limits, policy error handling, fp classification, constant-evaluation helpers, optional ccmath `ldexp`, and standard `<type_traits>`. NVRTC paths use device `::trunc`, `::truncf`, and `ldexp`.

## Integration Points
This header is included by other special functions that need truncation or integer conversion, including `sin_pi.hpp`. It follows Boost.Math policies for non-finite values and integer overflows. The conversion helpers provide a shared bridge for template code that accepts user-defined numeric types.

## Risks
User-defined numeric types may require ADL overloads or constructibility traits to behave as intended. NVRTC integer overflow handling differs from the host policy path by zeroing `r` before casting. The bounds checks are sensitive to target integer width and promoted result precision. Deprecated `llconvertert` can still be referenced by older code.

## Test/Build Signals
Tests should cover positive and negative fractional inputs, exact integers, non-finite values, integer conversion boundaries, non-constructible numeric wrappers, deprecated compatibility, and NVRTC compilation. Builds with and without constexpr `ldexp` support should both compile.
