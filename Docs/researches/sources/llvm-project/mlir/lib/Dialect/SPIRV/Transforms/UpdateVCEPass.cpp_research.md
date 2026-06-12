# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Transforms/UpdateVCEPass.cpp

## Purpose
This file implements the SPIR-V update-VCE pass, which deduces the minimal version, capability, and extension triple required by a `spirv::ModuleOp` while ensuring it remains allowed by the attached target environment.

## Important APIs/data structures
`UpdateVCEPass` is the pass implementation. Helpers `checkAndUpdateExtensionRequirements`, `checkAndUpdateCapabilityRequirements`, and `addAllImpliedCapabilities` update `SetVector` collections. The pass uses op interfaces `QueryMinVersionInterface`, `QueryExtensionInterface`, and `QueryCapabilityInterface`.

## Control flow
The pass requires a `spirv.target_env` attribute. It walks every operation, updates minimum version from op interfaces, validates and records op extension/capability requirements, handles special requirements for global variable descriptor decorations and linkage attributes, includes function argument/result types, and queries all operand/result/global types for type requirements. After the walk, it adds implied capabilities, raises the version for capability requirements, and writes a new `VerCapExtAttr` to the module VCE triple.

## Dependencies
The file depends on SPIR-V ops/types/target helpers, MLIR builders and visitors, LLVM string utilities, and optional values.

## Integration points
This pass closes the loop between actual module contents and the `spirv.module` VCE metadata used by serialization and validation. It must stay aligned with requirement data encoded by SPIR-V op/type definitions.

## Risks
The pass assumes all processed value types are `spirv::SPIRVType`. It validates minimum versions but leaves a TODO for maximum version consistency. Missing target env is fatal. Linkage and descriptor decoration requirements are handled manually, so future decorations may need similar explicit logic.

## Test/build signals
Tests should cover missing target env, op and type capability/extension deduction, descriptor set/binding requiring Shader capability, linkage attributes, implied capabilities, capability-driven version bumps, and errors when target env disallows a requirement.
