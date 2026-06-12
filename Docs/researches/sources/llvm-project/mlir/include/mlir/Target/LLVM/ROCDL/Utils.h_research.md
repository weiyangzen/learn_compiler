# Research: sources/llvm-project/mlir/include/mlir/Target/LLVM/ROCDL/Utils.h

## Purpose
Declares ROCDL/AMDGPU serialization helpers, ROCm path discovery, device library selection, ISA assembly/linking, and kernel metadata extraction.

## Important APIs/Data Structures
Important APIs include `getROCMPath()`, `AMDGCNLibraries` bitmask enum, `assembleIsa`, `linkObjectCode`, and `ROCDL::SerializeGPUModuleBase`. The serializer stores `ROCDLTargetAttr`, toolkit path, bitcode libraries, and selected device libraries, with hooks for `appendStandardLibs`, `handleModulePreLink`, `handleBitcodeFile`, `compileToBinary`, and `moduleToObjectImpl`. Metadata helpers include `getAMDHSAKernelsELFMetadata` and `getKernelMetadata`.

## Control Flow
Serialization resolves ROCm options, adds control variables/module flags, links selected device libraries, translates/optimizes LLVM IR, assembles ISA, links object code, and can derive kernel-table metadata from ELF data.

## Dependencies
Depends on GPU/ROCDL dialects, MLIR attributes, `ModuleToObject`, LLVM AMDGPU tools, ROCm library layout, and optional linker paths.

## Integration Points
Integrated by GPU offload compilation for AMD targets and target attribute interfaces that need kernel metadata attached to compiled objects.

## Risks
ROCm installation differences, ABI version flags, device-library selection, and ELF metadata parsing are fragile integration points. Incorrect control variables can silently affect math/codegen semantics.

## Test/Build Signals
Signals include ROCDL serialization tests, ROCm device library linking tests, AMDGPU backend availability checks, and kernel metadata extraction tests.
