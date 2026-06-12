# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/IR/CMakeLists.txt

## Purpose
Defines the `MLIRBufferizationDialect` library containing Bufferization dialect operations, interfaces, type interfaces, deallocation utilities, and control-flow helpers.

## Important APIs/data structures
Uses `add_mlir_dialect_library(MLIRBufferizationDialect ...)`. Source files include allocation, bufferizable, deallocation, view-flow, and type interfaces; dialect initialization; operations; and unstructured control-flow helpers. Generated dependencies include `MLIRAllocationOpInterfaceIncGen`, `MLIRBufferizationOpsIncGen`, and `MLIRBufferizationEnumsIncGen`.

## Control Flow
CMake compiles all IR sources into one public dialect library, declares required generated headers, and links dialect/interface libraries that operation implementations depend on.

## Dependencies
Public link dependencies include Affine, Arith, DestinationStyleOpInterface, Dialect, Func, FunctionInterfaces, IR, SparseTensor, SubsetOpInterface, Tensor, and MemRef.

## Integration Points
All bufferization transforms, pipelines, transform ops, and extensions link this core library. It is the common provider of op classes, interfaces, and generated enum definitions.

## Risks
Generated dependency omissions cause nondeterministic build-order failures. Link dependency omissions can fail only in downstream libraries that instantiate operation methods.

## Test/build signals
Successful build of `MLIRBufferizationDialect` is the main signal. Dialect parser/verifier tests indirectly validate that generated ops and linked dialects are complete.
