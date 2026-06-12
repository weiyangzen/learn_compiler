# Research: sources/llvm-project/mlir/lib/Conversion/GPUToROCDL/GPUToROCDL.td

## Purpose
This tablegen file reserves a DRR pattern definition point for GPU-to-ROCDL conversion patterns.

## Important APIs/data structures
It includes `mlir/IR/PatternBase.td` and is guarded by `MLIR_CONVERSION_GPUTOROCDL_TD`. No concrete rewrite patterns are currently defined in the file.

## Control Flow
The file is consumed by CMake through `mlir_tablegen(... -gen-rewriters)`, which emits `GPUToROCDL.cpp.inc`. Since there are no active patterns, the generated include only provides the standard generated-pattern scaffolding expected by the C++ lowering file.

## Dependencies
Its only explicit dependency is MLIR pattern tablegen infrastructure. Semantic conversion logic currently lives in `LowerGpuOpsToROCDLOps.cpp`.

## Integration Points
`LowerGpuOpsToROCDLOps.cpp` includes `GPUToROCDL.cpp.inc` and calls `populateWithGenerated(patterns)`, leaving this file as the extension point for future declarative rewrites.

## Risks
Because the file is empty apart from includes and guards, readers may overestimate generated coverage. Adding new DRR patterns must stay consistent with the manually registered C++ patterns and pass legality.

## Test/build signals
Build success of `MLIRGPUToROCDLIncGen` confirms the tablegen file parses. Behavioral tests will only change once actual rewrite definitions are added.
