# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/test_value.hpp

## Purpose
This header helps Boost.Math tests create typed numeric constants from a decimal literal and its string form, choosing the least lossy construction route for built-in, multiprecision, and user-defined types.

## Important APIs/data structures
- `largest_float` is `__float128` when available, otherwise `long double`.
- `create_test_value<T>` overloads construct from `largest_float`, from `const char*`, or from `boost::lexical_cast`.
- `BOOST_MATH_TEST_VALUE(T, x)` creates a typed test value from literal `x` and string `#x`.
- `BOOST_MATH_HUGE_TEST_VALUE(T, x)` handles values that require long double or quad exponent range when available.

## Control flow
The macro expands to `create_test_value<T>` with two compile-time boolean tags. The first tag selects direct conversion when `numeric_limits<T>` is binary, precision fits in `largest_float`, and conversion is supported. The second tag records whether `T` is constructible from `const char*`. If direct conversion is unsuitable, construction from string is preferred; otherwise non-standalone builds fall back to `boost::lexical_cast`.

## Dependencies
It includes `boost/cstdfloat.hpp`, optionally `boost/lexical_cast.hpp`, plus standard limits and type traits. It relies on `BOOST_HAS_FLOAT128`, `BOOST_MATH_STANDALONE`, and optional instrumentation macro `BOOST_MATH_INSTRUMENT_CREATE_TEST_VALUE`.

## Integration points
This is primarily test infrastructure for constants in Boost.Math test cases. It supports multiprecision and fixed-point types that should not be initialized through a rounded `double` literal.

## Risks
The macro requires decimal floating literals with a decimal point; integer-looking tokens can choose unintended literal semantics. Standalone mode cannot use lexical cast, so unsupported types hit a static assertion. Direct conversion can still be inappropriate if a user-defined type's conversion traits are misleading. Large tables may compile slowly because string construction and type dispatch are not cheap.

## Test/build signals
Signals include builds with and without `BOOST_HAS_FLOAT128`, standalone versus Boost-enabled builds, construction of built-in floats, multiprecision string-constructible types, lexical-cast-only types, and instrumentation confirming overload selection.
