# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/numerical_differentiation.hpp

## Purpose

This header is a deprecated compatibility shim for older include paths. It forwards users to `boost/math/differentiation/finite_difference.hpp`.

## Important APIs and Data Structures

- Includes `<boost/math/differentiation/finite_difference.hpp>`.
- Includes `boost/math/tools/header_deprecated.hpp`.
- Invokes `BOOST_MATH_HEADER_DEPRECATED("<boost/math/differentiation/finite_difference.hpp>");`.

## Control Flow

The header performs no runtime work and declares no new functions. Inclusion brings in the replacement finite-difference API and emits a compile-time deprecation diagnostic through the Boost.Math deprecation macro.

## Dependencies

It depends on the replacement differentiation header and on the local header-deprecation portability wrapper.

## Integration Points

Existing code that includes `boost/math/tools/numerical_differentiation.hpp` continues to compile while receiving guidance to move to the newer differentiation namespace/header.

## Risks

Any future removal of this shim will break legacy include paths. Diagnostic behavior depends on compiler and Boost/standalone mode. The replacement header owns the actual API surface, so this file can mask migration needs.

## Test and Build Signals

Build signals include successful inclusion from legacy code, visibility of finite-difference declarations, and the expected deprecation message. No runtime tests are specific to this shim.
