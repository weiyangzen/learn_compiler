# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/Tensor.h

## Purpose
This header exposes the C API entry point for registering and loading the MLIR Tensor dialect. It is a thin binding layer that lets C and non-C++ clients obtain the Tensor dialect handle and include the generated C pass declarations for Tensor transforms.

## Important APIs/Data Structures
- `MLIR_DECLARE_CAPI_DIALECT_REGISTRATION(Tensor, tensor)` declares `mlirGetDialectHandle__tensor__`.
- The included `mlir/Dialect/Tensor/Transforms/Passes.capi.h.inc` contributes generated C declarations for Tensor-specific passes.
- It relies on the opaque MLIR C handle types from `mlir-c/IR.h`.

## Control Flow
There is no runtime control flow in this header. Clients obtain a dialect handle, insert it into a registry, register it with a context, or load it through the generic dialect-handle APIs declared in `IR.h`.

## Dependencies
The only direct dependency is `mlir-c/IR.h`, plus the generated Tensor pass CAPI include. The generated include must be produced by the TableGen pass pipeline during the build.

## Integration Points
This header integrates Tensor dialect registration with C clients, plugin-style dialect lookup, and C pass manager users that want Tensor transform pass constructors.

## Risks
The header is only a declaration surface; linkage fails if the Tensor dialect CAPI implementation or generated pass declarations are not built. Consumers must still load or register the dialect with an `MlirContext` before parsing or constructing Tensor IR.

## Test/Build Signals
Useful signals include successful C API compilation including this header, presence of generated `Passes.capi.h.inc`, and tests that call the declared Tensor dialect handle through `mlirDialectHandleLoadDialect`.
