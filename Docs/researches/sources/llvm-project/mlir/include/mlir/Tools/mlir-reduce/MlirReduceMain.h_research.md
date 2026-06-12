# Research: sources/llvm-project/mlir/include/mlir/Tools/mlir-reduce/MlirReduceMain.h

## Purpose

`MlirReduceMain.h` declares the entry point for the MLIR reducer driver.

## Important APIs and Data Structures

- `mlirReduceMain(int argc, char **argv, MLIRContext &context)` returns `LogicalResult`.
- The caller supplies an `MLIRContext` with required dialect registrations.

## Control Flow

A reducer binary initializes an MLIR context, then forwards command-line arguments. The implementation parses the input module, runs reduction strategies against an interestingness test, and reports success or failure.

## Dependencies

The header depends only on MLIR support aliases and a forward-declared `MLIRContext`.

## Integration Points

It is used by `mlir-reduce` and custom reducer wrappers. It integrates with MLIR parsing, reduction passes/strategies, and external test commands configured through CLI.

## Risks

The API leaves dialect setup to the caller; missing dialects prevent parsing. Reduction can invoke external commands and mutate candidate IR, so driver configuration and temporary-file behavior are important outside this header.

## Test and Build Signals

Signals include reducer driver build tests, parsing with registered dialects, interestingness-command integration tests, and reduction tests that preserve failure reproduction while simplifying IR.
