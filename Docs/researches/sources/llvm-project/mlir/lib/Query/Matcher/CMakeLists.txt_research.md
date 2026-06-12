# Research: sources/llvm-project/mlir/lib/Query/Matcher/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRQueryMatcher` library containing matcher collection, parser, registry, variants, diagnostics, and error-building support.

## Important APIs/data structures
The target is declared with `add_mlir_library(MLIRQueryMatcher ...)`. Sources include `MatchFinder.cpp`, `MatchersInternal.cpp`, `Parser.cpp`, `RegistryManager.cpp`, `VariantValue.cpp`, `Diagnostics.cpp`, and `ErrorBuilder.cpp`. It exposes matcher headers and links publicly with `MLIRIR` and `MLIRParser`.

## Control Flow
CMake compiles the matcher implementation files into one library and publishes dependencies needed by consumers. The parser dependency is public because matcher parsing and query sessions interact with MLIR source manager/parser types.

## Dependencies
The target depends on core IR for `Operation`, locations, walking, and matcher execution, plus parser support for query/matcher integration.

## Integration Points
The parent `MLIRQuery` target links this library. Query command implementations use it to parse matcher expressions, build dynamic matchers, collect matches, and report diagnostics.

## Risks
Omitting `VariantValue.cpp` or registry/parser sources would break dynamic matcher construction. Public dependency changes can affect external tools that link only `MLIRQueryMatcher`.

## Test/build signals
Build success validates source and dependency coverage. Matcher parser, autocomplete, diagnostics, registry, and match-finding tests provide functional signals.
