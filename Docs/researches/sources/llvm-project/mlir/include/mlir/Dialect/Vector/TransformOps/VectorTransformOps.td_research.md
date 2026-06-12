# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/TransformOps/VectorTransformOps.td

## Purpose
`VectorTransformOps.td` defines Transform dialect operations that describe Vector dialect conversion and rewrite pattern sets. These ops let transform scripts request specific Vector lowerings, canonicalizing rewrites, and conversion patterns.

## Important APIs/Data Structures
Conversion descriptor ops include `ApplyVectorToLLVMConversionPatternsOp`. Pattern descriptor ops include cast-away-leading-one-dim, rank-reducing subview, drop-unit-dims, transfer permutation, lower bitcast/broadcast/contraction/create-mask/masks/masked-transfers/materialize-masks, multi-reduction reorder/flatten/unroll, lower outerproduct/gather/scan/shape_cast/transfer/transpose/interleave, interleave/deinterleave-to-shuffle, narrow-type rewrite, split-transfer full/partial, transfer-to-scf, fold arith extension, elementwise-to-vector, reduction-to-contract, sink vector/mem ops, and flatten vector transfer ops.

Several ops carry attributes from `VectorTransformsBase.td`, including contract lowering, multi-reduction lowering, transpose lowering, and transfer splitting strategies. Other options include maximum transfer rank, full unroll, AVX2 transpose lowering, target vector bitwidth, and conversion flags for reassociation/index width/alignment.

## Control Flow
At TableGen time, each definition emits a Transform dialect op class with descriptor interfaces. At runtime, these transform ops populate pattern sets or conversion pattern sets rather than directly rewriting IR themselves. Transform execution interprets the descriptors and applies the requested pattern population.

## Dependencies
The file includes Transform dialect definitions and interfaces, Vector transform base enums, side-effect interfaces, and op base definitions.

## Integration Points
Generated transform ops are included by `VectorTransformOps.h` and implemented in Vector transform-op sources. They connect transform scripts to C++ pattern population functions declared in Vector rewrite/lowering headers.

## Risks
Descriptor ops must stay aligned with the actual pattern population functions and option enums. Some descriptions note phase assumptions, such as late lowering after bufferization or little-endian-only narrow rewrites; applying them in the wrong pipeline position can produce invalid or poor IR.

## Test/Build Signals
TableGen generation of transform op includes and docs is the build signal. Transform dialect tests should parse these ops, verify option defaults, and confirm they populate the intended patterns in end-to-end transformations.
