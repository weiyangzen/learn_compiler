# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/IR/CMakeLists.txt

## Purpose

This CMake file defines the tensor dialect IR libraries. It builds the core `MLIRTensorDialect` target plus separate interface-implementation libraries for tensor infer-type and tiling behavior.

## Important APIs/data structures

- `LLVM_OPTIONAL_SOURCES` lists tensor IR and interface implementation sources.
- `add_mlir_dialect_library(MLIRTensorDialect ...)` builds the core tensor dialect from `TensorDialect.cpp`, `TensorOps.cpp`, and `ValueBoundsOpInterfaceImpl.cpp`.
- `add_mlir_dialect_library(MLIRTensorInferTypeOpInterfaceImpl ...)` builds external reification models from `TensorInferTypeOpInterfaceImpl.cpp`.
- `add_mlir_dialect_library(MLIRTensorTilingInterfaceImpl ...)` builds tiling interface implementations from `TensorTilingInterfaceImpl.cpp`.

## Control Flow

CMake declares optional sources, then configures the core tensor dialect target with generated op dependency `MLIRTensorOpsIncGen`. It configures the infer-type implementation target and the tiling implementation target as separate libraries with their own public link dependencies.

## Dependencies

The core tensor dialect links many MLIR components, including affine, arith, arith utils, cast interfaces, complex, destination-style op interface, dialect utils, IR, infer int range, infer type, parallel combining, runtime verification, shaped op interfaces, side effects, support, value bounds, and view-like interfaces.

The infer-type implementation target links affine, IR, infer type interface, support, and tensor dialect. The tiling implementation target links affine, affine utils, arith utils, dialect utils, IR, linalg dialect/utils, SCF, support, tensor dialect, tensor utils, tiling interface, and value bounds.

## Integration Points

The core target provides tensor dialect operations and promised interfaces. The infer-type and tiling targets let clients opt into external interface models separately from the base dialect. This split matches the registration functions implemented in the corresponding `.cpp` files.

## Risks

The core dialect declares promised interfaces in code; missing implementation libraries at runtime can leave promised interfaces unresolved for clients that expect them. Adding operations or interface models requires synchronized updates to sources, generated dependencies, and link libraries.

## Test/build signals

Build success for `MLIRTensorDialect`, `MLIRTensorInferTypeOpInterfaceImpl`, and `MLIRTensorTilingInterfaceImpl` validates target configuration. Link errors about generated tensor ops, interface symbols, affine utilities, linalg, SCF, or value bounds should be traced to this file. Runtime tests should load the dialect and register external interface models separately.
