# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/is_constant_evaluated.hpp

## Purpose

This header provides a portable macro, `BOOST_MATH_IS_CONSTANT_EVALUATED(x)`, for detecting constant-evaluation contexts or approximating that support on older compilers.

## Important APIs and Data Structures

- `BOOST_MATH_IS_CONSTANT_EVALUATED(x)` expands to `std::is_constant_evaluated()`, `__builtin_is_constant_evaluated()`, `__builtin_constant_p(x)`, or `false`.
- Feature macros include `BOOST_MATH_HAS_IS_CONSTANT_EVALUATED`, `BOOST_MATH_HAS_BUILTIN_IS_CONSTANT_EVALUATED`, `BOOST_MATH_USING_BUILTIN_CONSTANT_P`, and `BOOST_MATH_NO_CONSTEXPR_DETECTION`.

## Control Flow

Preprocessor probes first check `<version>` and `__cpp_lib_is_constant_evaluated`, then compiler builtins through `__has_builtin`, MSVC version, and GCC version. The final macro definition chooses the best available implementation subject to Boost.Math constexpr compatibility macros.

## Dependencies

The header includes `boost/math/tools/config.hpp` and conditionally includes `<version>` and `<type_traits>`.

## Integration Points

Boost.Math constexpr-capable algorithms can branch around operations unsuitable for compile-time evaluation. The `x` argument supports the `__builtin_constant_p` fallback path.

## Risks

Fallback behavior is not semantically identical across compilers. `__builtin_constant_p(x)` tests expression constancy rather than C++20 constant evaluation. Incorrect feature detection can change overload selection or constexpr behavior.

## Test and Build Signals

Build coverage should include C++14, C++17, and C++20 modes across GCC, Clang, and MSVC. Behavioral tests should verify constexpr and runtime branches when the macro is used by downstream algorithms.
