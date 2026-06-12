# Research: sources/llvm-project/mlir/examples/standalone/standalone-opt/standalone-opt.cpp

## Purpose
Implements an `mlir-opt`-style driver for the standalone dialect.

## Important APIs/Data Structures
`mlir::registerAllPasses`, `mlir::standalone::registerPasses`, `mlir::DialectRegistry`, registry insertion of standalone/arith/func dialects, and `MlirOptMain`.

## Control Flow
Main registers global and standalone passes, creates a dialect registry containing the dialects the tool expects to parse, then delegates command-line parsing and pass execution to `MlirOptMain`.

## Dependencies
Depends on MLIR arith/func dialects, all-pass registration, opt main support, standalone dialect/pass headers, and linked libraries from CMake.

## Integration Points
Built as `standalone-opt` and used by standalone tests to parse, transform, and print standalone IR.

## Risks
Only selected dialects are inserted despite including all-dialect headers; IR using other dialects may need registry changes.

## Test/Build Signals
Running the executable with standalone IR and pass options should parse and execute, including the `standalone-switch-bar-foo` pass.
