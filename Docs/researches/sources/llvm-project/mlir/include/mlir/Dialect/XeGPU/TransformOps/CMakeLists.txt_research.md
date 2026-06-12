# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/TransformOps/CMakeLists.txt

## Purpose

This CMake file wires XeGPU transform operation TableGen into the MLIR build. It declares the TableGen source and generated include/doc targets for transform dialect extension operations.

## Important APIs and Data Structures

The build rules set `LLVM_TARGET_DEFINITIONS` to `XeGPUTransformOps.td`, generate `XeGPUTransformOps.h.inc` with `-gen-op-decls`, generate `XeGPUTransformOps.cpp.inc` with `-gen-op-defs`, register `MLIRXeGPUTransformOpsIncGen`, and emit transform op documentation through `add_mlir_doc`.

## Control Flow

CMake configures TableGen generation before C++ compilation. Headers include the generated declarations, and implementation files include the generated definitions. Documentation generation also consumes the same TableGen source.

## Dependencies

It depends on MLIR CMake macros `mlir_tablegen`, `add_public_tablegen_target`, and `add_mlir_doc`, plus the local `XeGPUTransformOps.td` file.

## Integration Points

The generated `.inc` files are consumed by `XeGPUTransformOps.h` and corresponding implementation sources. The public tablegen target is used by libraries that need generated transform op declarations.

## Risks

Target naming and generated file names must stay aligned with includes in C++ headers and sources. If new transform ops are added without regenerating the right declarations or docs, builds or documentation checks can fail.

## Test/Build Signals

Primary signals are successful CMake configuration, successful `MLIRXeGPUTransformOpsIncGen` generation, and downstream compilation of files including `XeGPUTransformOps.h.inc` and `XeGPUTransformOps.cpp.inc`.
