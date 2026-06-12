# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/header_deprecated.hpp

## Purpose

This small portability header defines `BOOST_MATH_HEADER_DEPRECATED(expr)`, the Boost.Math-local mechanism for emitting deprecated-header diagnostics.

## Important APIs and Data Structures

- `BOOST_MATH_HEADER_DEPRECATED(expr)` maps to `BOOST_HEADER_DEPRECATED(expr)` in full Boost builds.
- In standalone mode it expands to compiler-specific pragma diagnostics for MSVC or `_Pragma(message ...)` on other supported compilers.

## Control Flow

All behavior is preprocessor-controlled. The header checks `BOOST_MATH_STANDALONE`; non-standalone builds include Boost.Config's header deprecation support, while standalone builds define a local message macro.

## Dependencies

The non-standalone path depends on `<boost/config/header_deprecated.hpp>`. The standalone path depends only on compiler pragma support.

## Integration Points

Deprecated forwarding headers include this file and invoke `BOOST_MATH_HEADER_DEPRECATED("<replacement>")` to tell users which newer header to include.

## Risks

Diagnostic syntax differs by compiler, and the standalone fallback is less rich than Boost.Config's implementation. The macro emits build-time messages only; it does not prevent use of deprecated headers.

## Test and Build Signals

Build signals are successful preprocessing in standalone and non-standalone modes and a visible compiler deprecation message from headers that invoke the macro. Tests should verify that replacement strings are preserved.
