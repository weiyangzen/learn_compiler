# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/IR/CMakeLists.txt

## Purpose
Defines TableGen generation for GPU dialect ops, docs, op interfaces, enums, compilation attribute interfaces, device mapper enums, and attributes.

## Important APIs/Data Structures
Uses `add_mlir_dialect(GPUOps gpu)`, `add_mlir_doc`, TableGen over `GPUBase.td`, `ParallelLoopMapperAttr.td`, `GPUOps.td`, `CompilationAttrInterfaces.td`, and `GPUDeviceMappingAttr.td`, with targets such as `MLIRGPUOpInterfacesIncGen`, `MLIRParallelLoopMapperEnumsGen`, `MLIRGPUOpsEnumsGen`, `MLIRGPUCompilationAttrInterfacesIncGen`, `MLIRGPUDeviceMapperEnumsGen`, and `MLIRGPUOpsAttributesIncGen`.

## Control Flow
CMake generates the primary GPU dialect/op declarations, then switches TableGen inputs to generate interfaces, enums, compilation attribute interfaces, device mapping enums, and attribute defs.

## Dependencies
Depends on MLIR CMake TableGen macros and the listed GPU TableGen files.

## Integration Points
Generated compilation attr interfaces are consumed by `CompilationAttrInterfaces.td` users and GPU IR headers/implementations; op/interface/enum/attribute outputs feed the GPU dialect public API.

## Risks
Multiple `LLVM_TARGET_DEFINITIONS` switches make target ordering easy to break. Missing generated target dependencies can fail only under parallel builds.

## Test/Build Signals
Build signals are successful generation of all GPU op, interface, enum, attribute, and compilation interface include files plus GPU op docs.
