# Research: sources/llvm-project/mlir/include/mlir/Conversion/TensorToLinalg/TensorToLinalg.h

## Purpose

`TensorToLinalg.h` declares pattern population for translating selected Tensor dialect operations to Linalg operations.

## Important APIs and Data Structures

The key API is `populateTensorToLinalgPatterns(RewritePatternSet &patterns)`. It uses MLIR dialect conversion infrastructure and a `RewritePatternSet`.

## Control Flow

Conversion clients allocate a pattern set and call the populate function. Those patterns are then applied by a pass or dialect conversion driver to rewrite tensor operations into Linalg operations where supported.

## Dependencies

The header includes `mlir/Transforms/DialectConversion.h`. Semantic dependencies include Tensor dialect inputs, Linalg dialect outputs, and rewrite pattern application.

## Integration Points

The patterns back the pass declared in `TensorToLinalgPass.h` and the `convert-tensor-to-linalg` pass in `Passes.td`, which depends on arith and linalg dialects.

## Risks

Only supported Tensor operations are converted; pipelines must handle remaining tensor operations separately. Shape and indexing semantics must be preserved when moving to Linalg.

## Test and Build Signals

Build signals include successful inclusion and linking of pattern implementations. Test signals include tensor operations converting to legal Linalg/arith IR under `convert-tensor-to-linalg`.
