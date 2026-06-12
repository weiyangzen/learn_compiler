# Research: sources/llvm-project/mlir/include/mlir/Tools/mlir-query/MlirQueryMain.h

## Purpose

`MlirQueryMain.h` declares the entry point for the `mlir-query` interactive/query driver.

## Important APIs and Data Structures

- `mlirQueryMain(int argc, char **argv, MLIRContext &context, const query::matcher::Registry &matcherRegistry)` returns `LogicalResult`.
- The matcher registry supplies available query matchers.
- The MLIR context owns parsed IR state and registered dialects.

## Control Flow

A tool prepares an `MLIRContext` and matcher registry, then passes command-line arguments to `mlirQueryMain`. The implementation parses input, accepts query commands, and evaluates matchers from the registry against MLIR operations.

## Dependencies

The header depends on `mlir/Query/Matcher/Registry.h` and MLIR support aliases.

## Integration Points

This API connects command-line query tooling to the MLIR query matcher subsystem. Embedders can provide a custom matcher registry or context setup.

## Risks

The context must have dialects needed for input parsing. Matcher registry contents define query language behavior, so missing registrations lead to unavailable commands or matches. Interactive flows may surface errors through diagnostics rather than the final `LogicalResult` alone.

## Test and Build Signals

Signals include `mlir-query` build tests, matcher registry tests, command parsing tests, and query execution tests over representative MLIR modules.
