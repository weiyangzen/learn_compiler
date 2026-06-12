# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVAttributes.td

## Purpose
This TableGen file defines SPIR-V dialect attributes for target and ABI metadata used by SPIR-V lowering and environment modeling. It covers entry point ABI, extension/capability arrays, linkage attributes, cooperative matrix properties, cache controls, and resource limits.

## Important APIs/Data Structures
`SPIRV_Attr` is the shared `AttrDef` base bound to `SPIRV_Dialect`. `SPIRV_EntryPointABIAttr` stores optional workgroup size, subgroup size, and target width. `SPIRV_ExtensionArrayAttr` and `SPIRV_CapabilityArrayAttr` are typed arrays. `SPIRV_LinkageAttributesAttr` stores linkage name and linkage type. Cooperative matrix properties model Vulkan cooperative matrix capabilities. Cache control attributes encode cache level and load/store cache control enum values. `SPIRV_ResourceLimitsAttr` provides default and optional limits for compute shared memory, workgroup invocations, workgroup size, subgroup size, controllable subgroup bounds, and cooperative matrix properties.

## Control Flow
There is no runtime control flow. TableGen emits attribute classes, storage, accessors, builders, parsers, and printers. Most attributes use struct-style assembly formats. Default-valued parameters are materialized through generated builders and printers.

## Dependencies
The file includes `SPIRVBase.td`, which provides the SPIR-V dialect, enum attribute definitions, and type names used by the parameters. It depends on MLIR TableGen support for `AttrDef`, typed array attributes, optional/default parameters, and assembly format generation.

## Integration Points
`SPIRVAttributes.h` includes the generated classes from this file. Target environment attributes use `ResourceLimitsAttr`. Lowering and ABI assignment code can attach entry point ABI and interface/linkage metadata. Availability and legality checks can inspect resource limits and cooperative matrix properties when targeting a concrete environment.

## Risks
Default values must match Vulkan/SPIR-V expectations; stale defaults can cause invalid or overly conservative lowering. Optional parameters need stable assembly behavior so textual IR remains round-trippable. Cooperative matrix and cache-control attributes include extension-specific concepts, so consumers must guard them with target capability/extension checks.

## Test/Build Signals
Build signals include generated `SPIRVAttributes.h.inc` and `.cpp.inc`. Tests should cover round-trip parsing/printing for every attribute, default elision or printing behavior, typed array validation, and target environment construction using resource limits. Lowering tests should confirm entry point ABI attributes influence generated SPIR-V interface metadata.
