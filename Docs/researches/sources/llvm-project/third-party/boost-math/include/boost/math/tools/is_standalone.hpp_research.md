# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/is_standalone.hpp

## Purpose

This header detects whether Boost.Math is being used without the wider Boost dependency set and defines `BOOST_MATH_STANDALONE` when required headers are unavailable.

## Important APIs and Data Structures

- `BOOST_MATH_STANDALONE` is conditionally defined by preprocessor probes.
- The probe checks availability of Boost.Config, Boost.Assert, Boost.LexicalCast, Boost.ThrowException, Boost.Multiprecision cpp_int, and Boost.Core lexical cast support.

## Control Flow

When `__has_include` is available, the header tests all required Boost headers in one preprocessor condition. If any required header is missing, it defines standalone mode. Without `__has_include`, it makes no decision.

## Dependencies

There are no direct includes. The header relies entirely on preprocessor feature support.

## Integration Points

Many Boost.Math headers include this file before choosing between full Boost facilities and local standalone fallbacks. It affects diagnostics, configuration, exception helpers, and compatibility code.

## Risks

Header availability is an imperfect proxy for usable Boost integration. Toolchains without `__has_include` must define standalone mode externally if needed. A partial Boost install can trigger standalone behavior unexpectedly.

## Test and Build Signals

Build signals include correct macro behavior with full Boost, standalone-only include paths, and compilers with or without `__has_include`. Downstream headers should compile in both modes.
