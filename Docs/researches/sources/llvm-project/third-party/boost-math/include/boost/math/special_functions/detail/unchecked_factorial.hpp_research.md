# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/unchecked_factorial.hpp

## Purpose

`unchecked_factorial.hpp` provides fast, header-only factorial lookup for numeric types where the caller has already ensured that the index is in range. It avoids policy handling and overflow checks, serving as the data backend for Boost.Math factorial-style special functions.

## Important APIs/Data Structures

- `unchecked_factorial<T>(unsigned i)` returns `i!` as `T` using precision-based dispatch.
- `unchecked_factorial_imp<T>(i, precision_tag)` chooses the table for the requested precision.
- `unchecked_factorial_data<T, b>` stores static factorial tables for built-in floating types and optional `BOOST_MATH_FLOAT128_TYPE`.
- `max_factorial<T>` exposes the largest `i` whose factorial is representable in the selected table path.
- GPU-specific branches provide local constexpr arrays for supported types when global table storage or conversion helpers are unavailable.

## Control Flow

Specializations for `float`, `double`, `long double`, and optionally `BOOST_MATH_FLOAT128_TYPE` return directly from precomputed arrays. `unchecked_factorial<T>()` obtains `policies::precision<T, policy<>>::type`, then dispatches to `unchecked_factorial_imp`. Precision tags matching the built-in mantissa widths forward to the corresponding built-in table and convert the result to `T`.

For non-GPU generic fixed-precision types, `unchecked_factorial_imp<T, N>` builds a static array of 0! through 100! from decimal strings using `tools::convert_from_string<T>`. For variable-precision types tagged with precision `0`, it caches thread-local converted values and rebuilds them when `tools::digits<T>()` changes. Integral target types are rejected with a `static_assert`.

## Dependencies

The header depends on Boost.Math configuration, type traits, numeric limits, array support, and forward declarations from `math_fwd.hpp`. Non-GPU generic paths depend on `boost/math/tools/convert_from_string.hpp`. The implementation is shaped by macros including `BOOST_MATH_HAS_GPU_SUPPORT`, `BOOST_MATH_HAS_NVRTC`, `BOOST_MATH_USE_FLOAT128`, `BOOST_MATH_HAVE_CONSTEXPR_TABLES`, and platform mantissa constants such as `DBL_MANT_DIG` and `LDBL_MANT_DIG`.

## Integration Points

Higher-level Boost.Math factorial, gamma, binomial, and combinatorial helpers can use this unchecked accessor after validating domain and overflow constraints. `max_factorial<T>` is the companion trait those callers can use to define the safe table boundary. GPU annotations let CUDA/NVRTC-compatible special-function code reuse the same interface for `float` and `double` paths.

## Risks

The function performs no bounds checking; passing `i > max_factorial<T>::value` indexes out of range. Generic multiprecision conversion relies on decimal-string parsing and static or thread-local initialization, so it is heavier than the built-in floating tables and sensitive to thread-local support. `max_factorial<T>` depends on precision matching; unusual types with the same digit count as a built-in type may dispatch to that built-in table. GPU builds intentionally omit several non-device-friendly paths, so host-only assumptions can break device compilation.

## Test/Build Signals

Build signals include compiling host and GPU-annotated configurations, with and without constexpr tables, and with `BOOST_MATH_USE_FLOAT128` when available. Functional signals include exact results for small factorials, correct maximum values for `float` at 34 and `double`/`long double` at 170, correct generic fallback results through 100!, and caller-side tests proving requests never exceed `max_factorial<T>::value`.
