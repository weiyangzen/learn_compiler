# Research: sources/llvm-project/mlir/lib/Conversion/OpenMPToLLVM/CMakeLists.txt

## Purpose
This CMake file defines the `MLIROpenMPToLLVM` conversion library. It builds OpenMP-to-LLVM dialect conversion patterns and the conversion pass.

## Important APIs/data structures
- `add_mlir_conversion_library(MLIROpenMPToLLVM ...)` declares the target.
- `OpenMPToLLVM.cpp` is the implementation source.
- `DEPENDS MLIRConversionPassIncGen intrinsics_gen` ensures pass and intrinsic generated headers are available.
- Public link libraries include Arith-to-LLVM, Func-to-LLVM, IR, LLVM common conversion, LLVM dialect, MemRef-to-LLVM, OpenMP dialect, and Transforms.

## Control Flow
CMake creates the library target, associates generated dependencies, links the LLVM Core component, and publishes required MLIR conversion libraries. Runtime conversion behavior comes from `OpenMPToLLVM.cpp`.

## Dependencies
The link set matches the implementation's combined pipeline: arithmetic conversion, control-flow/assert conversion through included headers, function conversion, memref finalization, OpenMP dialect conversion, and LLVM dialect output.

## Integration Points
This library participates in broader LLVM lowering pipelines and depends on MemRef-to-LLVM conversion for OpenMP regions or operands that carry memref-related types after surrounding lowering.

## Risks
OpenMP lowering is a coordinating target that pulls in several conversion libraries. Missing `intrinsics_gen` or MemRef-to-LLVM dependencies can cause generated declaration or link failures. Adding new OpenMP op conversions may require corresponding dependency updates.

## Test/build signals
Build success of `MLIROpenMPToLLVM` confirms generated passes, intrinsic definitions, and linked conversion libraries are available. Functional tests should run OpenMP-to-LLVM pipelines containing OpenMP ops with converted operands, regions, type attributes, functions, arithmetic, control flow, and memrefs.
