# Research: sources/llvm-project/mlir/lib/RegisterAllPasses.cpp

## Purpose
Registers the global set of MLIR passes and common dialect pipelines for command-line/tool usage.

## Important APIs/data structures
Defines `mlir::registerAllPasses()`. It invokes general transforms, conversion passes, dialect pass registration functions, target LLVM IR transform passes, and selected pipeline registration helpers.

## Control Flow
The function runs a flat sequence: general passes, conversion passes, dialect-specific pass groups, then pipeline registrations for bufferization, sparse tensor, TOSA-to-Linalg, and GPU lowering pipelines.

## Dependencies
Depends on pass headers across MLIR conversion, dialect transform, target, and core transform libraries.

## Integration Points
Used by tools that parse textual pass pipelines from the global registry, especially command-line tools.

## Risks
Like the dialect/extension aggregators, this file is manual and can drift as new dialects or pipelines are added. It also pulls a broad link surface into all-users builds.

## Test/build signals
Pass pipeline tests and `mlir-opt --pass-pipeline` style smoke tests are the main runtime signals; build failures catch missing registration symbols.
