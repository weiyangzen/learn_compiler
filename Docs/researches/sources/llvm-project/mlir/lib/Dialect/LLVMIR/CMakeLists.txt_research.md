# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/CMakeLists.txt

## Purpose
Defines the CMake targets for LLVM-family MLIR dialect libraries: LLVM, NVVM, ROCDL, VCIX, and XeVM.

## Important APIs/data structures
The file declares `MLIRLLVMDialect`, `MLIRNVVMDialect`, `MLIRROCDLDialect`, `MLIRVCIXDialect`, and `MLIRXeVMDialect` with their source files, generated include dependencies, LLVM link components, and public MLIR link libraries.

## Control Flow
CMake creates each dialect library separately, attaches common LLVMIR header directories, lists tablegen outputs under `DEPENDS`, selects LLVM components such as `Core`, `AsmParser`, `BinaryFormat`, and `TargetParser`, and publishes MLIR dependencies for downstream use.

## Dependencies
The base LLVM dialect links MLIR call, control-flow, data-layout, function, range, type, memory-slot, pointer-memory-space, side-effect, support, and IR interfaces. Target dialects link the LLVM dialect plus GPU, OpenMP, side-effect, and target-specific generated conversion/op interfaces as needed.

## Integration Points
GPU target attachment and module serialization depend on these dialect libraries for target attributes and backend operations such as NVVM, ROCDL, and XeVM.

## Risks
Generated dependency lists are long and target-specific; missing one can break incremental or parallel builds. Public link dependency mistakes can surface far downstream in GPU compilation pipelines.

## Test/build signals
The strongest signals are successful builds of all five dialect libraries, generated intrinsic/op/conversion include availability, and downstream GPU target tests that attach and serialize NVVM, ROCDL, or XeVM targets.
