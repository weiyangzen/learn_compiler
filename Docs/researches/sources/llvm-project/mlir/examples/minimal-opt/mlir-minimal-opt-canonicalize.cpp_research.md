# Research: sources/llvm-project/mlir/examples/minimal-opt/mlir-minimal-opt-canonicalize.cpp

## Purpose
Implements a minimal `mlir-opt` driver that registers only the canonicalizer pass in addition to core opt infrastructure.

## Important APIs/Data Structures
`mlir::registerCanonicalizerPass`, `mlir::DialectRegistry`, `mlir::MlirOptMain`, and `mlir::asMainReturnCode`.

## Control Flow
The main function registers the canonicalizer pass, creates an empty dialect registry, and delegates command-line parsing, pass pipeline handling, parsing, and printing to `MlirOptMain`.

## Dependencies
Depends on `mlir/Tools/mlir-opt/MlirOptMain.h` and `mlir/Transforms/Passes.h`, with libraries supplied by its CMake file.

## Integration Points
Built as `mlir-minimal-opt-canonicalize` to demonstrate adding one transformation pass to the minimal optimizer driver.

## Risks
Only canonicalization is registered; pipelines requiring dialects or other passes will fail unless supplied elsewhere. Pulling in canonicalize also brings pattern rewrite and PDL-related dependencies.

## Test/Build Signals
The executable should accept standard mlir-opt options and run `canonicalize` on input IR when requested.
