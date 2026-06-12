# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/IR/TensorBase.td

## Purpose
This TableGen file defines the base Tensor dialect metadata. It describes the dialect’s scope as core tensor creation and manipulation operations that are broadly applicable across element types.

## Important APIs and Data Structures
`Tensor_Dialect` sets the dialect name to `tensor` and C++ namespace to `::mlir::tensor`. It enables a canonicalizer and constant materializer and declares dependent dialects: Affine, Arith, and Complex.

The description emphasizes that the builtin `tensor` type itself lives in the builtin dialect, not the Tensor dialect, and that tensor values are immutable. It points to destination-passing style as the lowering strategy used to eliminate redundant copies.

## Control Flow
This file is declarative TableGen input. MLIR TableGen consumes it to generate dialect registration, namespace, and documentation metadata used by the Tensor dialect.

## Dependencies
It includes `mlir/IR/OpBase.td` and references `affine::AffineDialect`, `arith::ArithDialect`, and `complex::ComplexDialect` as dependent dialects.

## Integration Points
The dialect definition is used by Tensor operation TableGen files and by generated `TensorOpsDialect` code included from `Tensor.h`. Its scope statement frames why more specialized functionality lives in dialects such as `sparse_tensor` or `linalg`.

## Risks
Changing dialect dependencies can affect op parsing/materialization and tool dialect loading. Broadening Tensor dialect scope without care can overlap with specialized dialects, which the file explicitly cautions against.

## Test and Build Signals
Build signals include generated Tensor dialect declarations and successful dialect registration. Tests should confirm canonicalizer and constant materializer availability and that dependent dialects are loaded when Tensor dialect functionality requires them.
