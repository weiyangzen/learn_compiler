# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/SPIRVAttachTarget.cpp

## Purpose
Implements the pass that attaches SPIR-V target environment attributes to GPU modules.

## Important APIs/data structures
Defines `SPIRVAttachTarget`, generated from `GpuSPIRVAttachTargetBase`. It creates `spirv::VerCapExtAttr` and `spirv::TargetEnvAttr` from version, client API, vendor, device type, device ID, capabilities, extensions, and default resource limits.

## Control Flow
The pass symbolizes string options into SPIR-V enums, fails if required symbols cannot be parsed, defaults missing device ID, filters capabilities/extensions to recognized enum values, builds the target environment, walks GPU modules, filters by regex, appends and uniquifies the target array.

## Dependencies
Depends on GPU dialect, SPIR-V dialect attributes, SPIR-V target support, pass infrastructure, builders, and LLVM regex.

## Integration Points
Provides SPIR-V backend metadata expected by GPU module serialization or conversion paths that consume `gpu.module` target arrays.

## Risks
Unrecognized capability and extension strings are ignored rather than causing immediate pass failure. Invalid core target fields do fail. Regex filtering can leave some modules without targets.

## Test/build signals
Tests should cover enum parsing failures, default device ID, capability/extension filtering, module matcher behavior, duplicate targets, and full `TargetEnvAttr` construction.
