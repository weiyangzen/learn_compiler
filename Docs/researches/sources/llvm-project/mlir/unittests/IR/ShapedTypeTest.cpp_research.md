# Research: sources/llvm-project/mlir/unittests/IR/ShapedTypeTest.cpp

## Purpose
`ShapedTypeTest.cpp` validates MLIR shaped type cloning, builder mutation, ranked tensor views, encoding helpers, and element-count overflow behavior for memref, tensor, and vector types.

## Important APIs and Data Structures
`ShapedType::clone`, `MemRefType::Builder`, `RankedTensorType::Builder`, `VectorType::Builder`, `UnrankedMemRefType`, `UnrankedTensorType`, `makeStridedLinearLayoutMap`, `AffineMapAttr`, `StringAttr`, `cloneWithEncoding`, `dropEncoding`, `ShapedType::getNumElements`, and `tryGetNumElements`.

## Control Flow
Each test constructs an `MLIRContext`, creates concrete builtin types, mutates shape or element-type inputs, and compares the resulting uniqued types against explicitly built expected values. Builder tests chain dimension edits, exercise temporary-builder copy paths, and rely on sanitizers to catch lifetime regressions. `TensorWithString` wraps `RankedTensorType` to test custom `classof` views over encoded tensors.

## Dependencies
Depends on MLIR builtin type and attribute infrastructure, affine-map layout helpers, dialect/type support, LLVM `SmallVector`, integer limits, and GoogleTest.

## Integration Points
The file is part of MLIR IR unit coverage and protects contracts consumed by type canonicalization, shape-changing rewrites, bufferization, vector transforms, and any code that treats ranked tensors as typed views based on encodings.

## Risks
Builder storage must not alias short-lived temporaries; clone operations must preserve memory space, layout, scalable dimensions, and encodings exactly. Element-count multiplication must detect overflow rather than wrapping, while the legacy throwing/non-optional path still needs stable behavior for valid shapes.

## Test and Build Signals
Build signal is successful compilation of the IR unit test target. Test signal is the `ShapedTypeTest.*` GoogleTest suite passing, preferably with ASan/UBSan enabled for the builder lifetime cases.
