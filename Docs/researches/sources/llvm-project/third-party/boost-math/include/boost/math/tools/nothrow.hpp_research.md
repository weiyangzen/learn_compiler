# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/nothrow.hpp

## Purpose

This portability header defines `BOOST_MATH_NOTHROW`, a Boost.Math macro for spelling non-throwing function declarations across full Boost and standalone configurations.

## Important APIs and Data Structures

- `BOOST_MATH_NOTHROW` maps to `BOOST_NOEXCEPT_OR_NOTHROW` when Boost.Config is available.
- In standalone mode it maps to `noexcept` for C++11 and later, otherwise `throw()`.

## Control Flow

Preprocessor branches first include `is_standalone.hpp`. Full Boost builds include `<boost/config.hpp>` and delegate to Boost.Config. Standalone builds choose syntax based on `__cplusplus`.

## Dependencies

The header depends on `boost/math/tools/is_standalone.hpp` and conditionally `<boost/config.hpp>`.

## Integration Points

Other Boost.Math headers use the macro for ABI- and compiler-compatible exception specifications without duplicating configuration logic.

## Risks

Exception-specification spelling can affect overloads and ABI on older compilers. The `__cplusplus` value is not always reliable on older MSVC modes unless configured correctly.

## Test and Build Signals

Build coverage should include standalone and non-standalone modes, C++03 and C++11-or-later modes where supported, and headers that use `BOOST_MATH_NOTHROW` in declarations.
