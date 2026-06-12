# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/TargetAndABI.cpp

## Purpose
This file implements helper utilities for SPIR-V target environment attributes and shader ABI attributes. It centralizes lookup, defaults, and derived choices for version/capability/extension availability, interface variables, entry points, addressing models, execution models, and memory models.

## Important APIs/data structures
`spirv::TargetEnv` wraps `TargetEnvAttr` and expands explicitly given extensions/capabilities with implied extensions and recursive implied capabilities. Public helpers include `getInterfaceVarABIAttrName`, `getInterfaceVarABIAttr`, `needsInterfaceVarABIAttrs`, `getEntryPointABIAttrName`, `getEntryPointABIAttr`, `lookupEntryPointABI`, `lookupLocalWorkGroupSize`, `getDefaultResourceLimits`, `getDefaultTargetEnv`, `lookupTargetEnv`, `lookupTargetEnvOrDefault`, `getAddressingModel`, `getExecutionModel`, and `getMemoryModel`.

## Control flow
`TargetEnv` construction populates internal sets from the target triple. `allows` checks individual or OR-list requirements. Attribute lookup walks parent function or symbol-table scopes. Model selection scans capabilities: Kernel drives OpenCL-style physical addressing and kernel execution/memory models, Shader drives logical/GLCompute/GLSL450 defaults, and PhysicalStorageBufferAddresses selects physical storage buffer addressing.

## Dependencies
The file depends on SPIR-V enums and attribute definitions, MLIR `Operation`, `SymbolTable`, `FunctionOpInterface`, `Builder`, and optional values.

## Integration points
Conversion legality, VCE updating, ABI lowering, and layout passes consume these helpers. The target env attribute name is the common contract for attaching target capabilities to module-like operations.

## Risks
Several choices are intentionally heuristic or hard-coded, such as PhysicalStorageBuffer64 selection. `lookupTargetEnv` only searches nearest symbol-table ancestors, so incorrectly placed attributes can be missed. Execution and memory model helpers fail if neither Kernel nor Shader capability is present.

## Test/build signals
Tests should cover default target construction, implied capability/extension allowance, nested target-env lookup, entry-point ABI lookup from nested ops, and model selection for Kernel, Shader, and PhysicalStorageBufferAddresses capability sets.
