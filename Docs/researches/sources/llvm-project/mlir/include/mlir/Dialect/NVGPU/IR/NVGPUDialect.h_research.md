# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/IR/NVGPUDialect.h

## Purpose
Provides the public C++ header for the NVGPU dialect, including generated attributes, types, dialect class, and operations.

## Important APIs/data structures
The header defines constants for warp size, CUDA block/grid limits, WGMMA M size, and TMA dimension constraints. It includes generated `NVGPUEnums.h.inc`, `NVGPUAttrDefs.h.inc`, `NVGPUTypeDefs.h.inc`, `NVGPUDialect.h.inc`, and `NVGPUOps.h.inc`.

## Control flow
No algorithms are implemented here. Including the header exposes generated classes and constants used by verifiers, conversions, and transformations.

## Dependencies
Depends on bytecode op interfaces, NVVM dialect, builtin types, dialect/operation definitions, inference and side-effect interfaces, and generated NVGPU include files.

## Integration points
NVGPU op implementations, transforms, conversions to NVVM, and tests include this header to access dialect types, attributes, operations, and target limits.

## Risks
The target constants are used for verifier and lowering assumptions; stale CUDA/PTX limits could reject legal programs or permit invalid ones. Generated include ordering must expose attributes/types before ops that reference them.

## Test/build signals
Successful compilation of the NVGPU dialect library validates include order. Op verifier tests should cover launch, WGMMA, and TMA constraints tied to the constants.
