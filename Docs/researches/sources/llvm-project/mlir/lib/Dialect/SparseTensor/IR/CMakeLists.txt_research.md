# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/CMakeLists.txt

## Purpose
This CMake file defines the SparseTensor dialect IR library and a shared header-only enums target. The enums target is deliberately kept independent of MLIR/LLVM internals because it is shared with runtime code.

## Important APIs/data structures
`MLIRSparseTensorEnums` is an `INTERFACE` library exposing `mlir/Dialect/SparseTensor/IR/Enums.h` for build and install interfaces. The file avoids `add_mlir_library` for this header-only target and manually calls `add_mlir_library_install` when possible. `MLIRSparseTensorDialect` is created with `add_mlir_dialect_library` from `SparseTensorDialect.cpp`, `SparseTensorInterfaces.cpp`, and detail parser/representation sources under `Detail/`.

## Control Flow
CMake first marks enum headers as header-only for IDE generators when needed, creates the interface enum library, adds source headers for build/install paths, and registers installation or a phony fallback. It then creates the dialect library with generated SparseTensor attr/op/type dependencies and public link libraries.

## Dependencies
`MLIRSparseTensorDialect` depends on generated targets `MLIRSparseTensorAttrDefsIncGen`, `MLIRSparseTensorOpsIncGen`, and `MLIRSparseTensorTypesIncGen`. It links Arith, ControlFlowInterfaces, Complex, Dialect, DialectUtils, IR, InferTypeOpInterface, LoopLikeInterface, Support, and `MLIRSparseTensorEnums`.

## Integration Points
The enums interface target is shared by both the dialect and SparseTensor runtime, preventing runtime utilities from inheriting MLIR/LLVM dependencies. The dialect target provides SparseTensor operation/type/attribute implementations to passes, parsers, and tools.

## Risks
The enum library has custom install behavior because it is header-only; changes to MLIR CMake helper behavior may require revisiting this manual setup. Adding new IR implementation files, generated dependencies, or linked interfaces requires updating this file. Accidentally adding MLIR dependencies to `MLIRSparseTensorEnums` would violate its runtime-sharing constraint.

## Test/build signals
Build signals include successful generation of SparseTensor attr/op/type includes, compilation of the dialect library, and installation/export of `MLIRSparseTensorEnums`. Tests should confirm runtime consumers can include `Enums.h` without MLIR/LLVM linkage and that the SparseTensor dialect loads in MLIR tools.
