# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/TransformOps/BufferizationTransformOps.h

## Purpose
Declares Bufferization transform dialect extension registration and includes generated transform op classes.

## Important APIs/Data Structures
`bufferization::registerTransformDialectExtension(DialectRegistry &registry)` is the exported API. The header also forward-declares `tensor::EmptyOp` and includes `BufferizationTransformOps.h.inc`.

## Control Flow
Tools register the extension with a dialect registry, enabling transform IR to apply bufferization-related transformations to payload IR.

## Dependencies
It depends on transform dialect generated operation support and Bufferization transform op TableGen output.

## Integration Points
Connects transform dialect scripts to Bufferization operations such as one-shot bufferization, empty tensor elimination, and buffer loop hoisting.

## Risks
Transform IR parsing requires the extension registration. Generated op declarations must match C++ implementation hooks.

## Test/Build Signals
Generated transform op includes, extension registration tests, and transform interpreter tests applying bufferization transforms validate it.
