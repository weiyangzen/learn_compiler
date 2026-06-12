# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/round_fwd.hpp

## Purpose
Declares Boost.Math rounding, truncation, and `modf` overloads before their full definitions are needed. It also defines `BOOST_MATH_STD_USING` so dependent headers can bring Boost rounding functions into local unqualified lookup alongside standard math names.

## Important APIs/Data Structures
- Forward declarations for `trunc`, `itrunc`, `ltrunc`, `lltrunc`, `round`, `iround`, `lround`, and `llround`, with and without policies.
- Forward declarations for `modf` returning fractional parts while storing integer parts as `T`, `int`, `long`, or `long long`.
- The `BOOST_MATH_STD_USING` macro is redefined to include Boost.Math rounding and truncation names.

## Control Flow
- This header contains no runtime control flow; it only publishes declarations and macro setup.
- Template return types use `tools::promote_args<T>::type` for value-returning round/trunc overloads and fixed integer types for integer-returning variants.

## Dependencies
- Includes Boost.Math config and promotion helpers.
- Depends on the full implementations in the corresponding rounding/truncation headers being included later by users that call the functions.

## Integration Points
- Used by detail headers such as `iconv.hpp` and t-distribution inversion that need declarations for `iround`/`itrunc` without forcing heavier implementation order.
- The macro extension affects later headers that use `BOOST_MATH_STD_USING` for argument-dependent lookup setup.

## Risks
- Because this header changes `BOOST_MATH_STD_USING`, include order matters; later headers rely on the macro having the expected expanded content.
- Declaration/definition drift with `round.hpp` or `trunc.hpp` would cause compile or link errors in template instantiations.
- The `long long` declarations assume compiler support consistent with Boost.Math configuration.

## Test/Build Signals
- Build tests should include headers that call `round`, `trunc`, and `modf` through `BOOST_MATH_STD_USING`.
- Compatibility tests should compile policy and non-policy overload calls for floating and integral argument types.
- This header's success signal is primarily compile-time: no standalone runtime behavior is expected.
