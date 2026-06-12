# Research: sources/llvm-project/mlir/lib/Conversion/XeGPUToXeVM/CMakeLists.txt

## Purpose

This CMake file declares the `MLIRXeGPUToXeVM` conversion library, which lowers XeGPU dialect operations into XeVM, LLVM, and supporting dialect operations.

## Important APIs/data structures

- `add_mlir_conversion_library(MLIRXeGPUToXeVM ...)` defines the target.
- `XeGPUToXeVM.cpp` is the implementation source.
- `ADDITIONAL_HEADER_DIRS` points at the public `mlir/Conversion/XeGPUToXeVM` include directory.
- `DEPENDS MLIRConversionPassIncGen` provides generated pass declarations.
- `LINK_COMPONENTS Core` links the LLVM core component.
- Public MLIR links cover Func, GPU, LLVM conversion/common support, LLVM dialect, XeVM dialect, Vector, Arith, Index, SCF, XeGPU, XeGPU utilities, Pass, Transform, and SCF transform support.

## Control Flow

At configure time, this file creates the conversion library target. At build time, it compiles `XeGPUToXeVM.cpp`, ensures generated pass headers are present, links LLVM Core, and links the dialect/conversion libraries used by the implementation.

## Dependencies

The target's dependency set reflects the implementation's dialect-conversion pass: LLVM type conversion, XeVM intrinsic ops, XeGPU source ops, vector reshaping/bitcasting, SCF structural type conversion, memref-to-integer materialization, arith/index casts, and GPU address-space handling.

## Integration Points

This target is the bridge between XeGPU-level conversion output and lower-level XeVM/LLVM lowering. It is expected to be linked into MLIR tools or pipelines that continue from `MLIRVectorToXeGPU` output toward executable GPU code.

## Risks

- Missing `MLIRSCFTransforms` would break the pass's structural type conversion support for SCF regions.
- Missing `MLIRLLVMCommonConversion` or `MLIRLLVMDialect` would break the custom LLVM type converter and generated LLVM ops.
- Omitting `MLIRXeGPUUtils` would break target chip/uArch queries used for DPAS lowering.
- The broad dependency list means changes to dialect boundaries can require CMake updates.

## Test/build signals

Build success of `MLIRXeGPUToXeVM` validates generated pass declarations and dialect linkage. Conversion tests should verify descriptor lowering, block load/store/prefetch, matrix load/store, gather/scatter lowering, DPAS lowering, atomic lowering, fences, and SCF type conversion materialization.
