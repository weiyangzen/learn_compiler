# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/Passes.td

## Purpose
This TableGen file defines the public Linalg pass set: form morphing, named/generic conversion, convolution simplification, elementwise-to-Linalg conversion, Linalg-to-loop lowering, unit-extent folding, elementwise fusion, scalar operand inlining, transpose/broadcast folding into elementwise ops, and block packing for matmul.

## Important APIs/Data Structures
The main pass definitions are `LinalgMorphOpsPass`, deprecated `LinalgGeneralizeNamedOpsPass` and `LinalgSpecializeGenericOpsPass`, `SimplifyDepthwiseConvPass`, `ConvertElementwiseToLinalgPass`, `ConvertLinalgToAffineLoopsPass`, `ConvertLinalgToLoopsPass`, `ConvertLinalgToParallelLoopsPass`, `LinalgFoldUnitExtentDimsPass`, `LinalgElementwiseOpFusionPass`, `LinalgInlineScalarOperandsPass`, `LinalgFoldIntoElementwisePass`, and `LinalgBlockPackMatmul`.

Options include morph direction booleans, unit-extent slice style, block factors, padding controls, MNK order, and inner/outer block transposition flags. Dependent dialect lists declare which dialects a pass requires.

## Control Flow
TableGen emits pass declarations and registration code included by `Passes.h`. At runtime, pass pipelines instantiate these passes by command-line names and options. The `linalg-morph-ops` pass provides a multi-direction representation conversion path among generic, category, and named forms, while legacy generalize/specialize passes are kept as deprecated compatibility entry points.

## Dependencies
The file includes `PassBase.td` and `Constraints.td`. Individual passes declare dependencies on Linalg, tensor, memref, affine, and SCF dialects depending on the generated IR they read or produce.

## Integration Points
The pass names become `mlir-opt` pipeline entries and C++ registration hooks. The block-pack matmul pass integrates with tensor pack/unpack and Linalg matmul/mmt4d-style transformations. Loop lowering passes connect Linalg to affine/scf lowering pipelines.

## Risks
Pass option defaults are externally visible behavior. Changing names, defaults, or dependent dialects can break pipelines and tests. The morphing pass has asymmetric guarantees: generalization is guaranteed but specialization is not, so callers must handle failed or partial specialization. Block packing has many layout knobs, making verifier and documentation coverage important.

## Test/Build Signals
Successful pass TableGen generation is the first build signal. Functional signals include `mlir-opt --pass-pipeline` recognition, tests for each command-line option, dialect dependency loading, deprecation behavior for legacy passes, and FileCheck tests for expected IR rewrites/lowerings.
