# Research: sources/llvm-project/mlir/include/mlir/InitAllPasses.h

## Purpose
Declares the aggregate pass registration helper for MLIR's global pass registry.

## Important APIs and Data Structures
The public API is `registerAllPasses()`.

## Control Flow
This header only declares the entry point. The implementation registers all known pass factories and command-line pass names with the global registry.

## Dependencies
No includes are required beyond the namespace declaration.

## Integration Points
Primarily used by MLIR command-line tools and tests that need textual pass pipeline parsing across all registered passes. Programmatic compiler pipelines usually instantiate passes directly.

## Risks
Global registration can hide missing explicit dependencies and may increase binary size or registration time. It is less suitable for narrowly scoped compiler libraries.

## Test and Build Signals
Tests should call `registerAllPasses` and parse representative pass pipeline strings. Build signal is linkage with all pass registration objects.
