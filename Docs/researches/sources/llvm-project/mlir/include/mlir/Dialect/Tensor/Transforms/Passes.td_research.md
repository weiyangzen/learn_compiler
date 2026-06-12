# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/Transforms/Passes.td

## Purpose
This TableGen file declares Tensor transform passes for MLIR's pass generation infrastructure.

## Important APIs and Data Structures
It defines `FoldTensorSubsetOpsPass` with pipeline name `fold-tensor-subset-ops`. The pass summary says it folds tensor subset ops into producer/consumer ops, currently including `tensor.extract_slice` into `vector.transfer_read` and `vector.transfer_write` into `tensor.insert_slice`.

## Control Flow
TableGen consumes this pass definition to generate C++ pass declaration, registration, and C API fragments. At runtime, the generated pass factory creates the C++ implementation associated with the declared pass.

## Dependencies
The pass depends on `affine::AffineDialect`, `tensor::TensorDialect`, and `vector::VectorDialect`. The file includes `mlir/Pass/PassBase.td`.

## Integration Points
The pass connects Tensor subset operations with vector transfer optimizations. It is exposed through generated declarations in `Passes.h` and generated C API files from the Tensor transforms CMake file.

## Risks
The declared dependent dialects must match what the implementation materializes; missing dialects can make pass pipelines fail when building rewritten IR. The pass description must remain aligned with the actual set of folding patterns.

## Test and Build Signals
Build signals are successful generation of pass declarations and registration. Test signals should run `fold-tensor-subset-ops` on extract/transfer-read and transfer-write/insert cases, including negative cases where folding is illegal.
