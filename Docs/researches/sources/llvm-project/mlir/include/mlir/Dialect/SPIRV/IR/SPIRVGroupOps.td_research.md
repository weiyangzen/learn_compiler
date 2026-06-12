# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVGroupOps.td

## Purpose
Defines SPIR-V group and subgroup operations for MLIR, including reductions, broadcasts, Intel subgroup block I/O, and KHR subgroup ballot.

## Important APIs/Data Structures
Operations include `KHR.GroupFMul`, `GroupBroadcast`, `GroupFAdd`, `GroupFMax`, `GroupFMin`, `GroupIAdd`, `KHR.GroupIMul`, `GroupSMax`, `GroupSMin`, `GroupUMax`, `GroupUMin`, `INTEL.SubgroupBlockRead`, `INTEL.SubgroupBlockWrite`, and `KHR.SubgroupBallot`. Common data structures are `SPIRV_ScopeAttr`, `SPIRV_GroupOperationAttr`, scalar/vector float/integer/bool operands, pointer operands, and fixed `vector<4xi32>` ballot results.

## Control Flow
These ops do not branch, but they impose cross-invocation execution constraints: all invocations in the relevant workgroup/subgroup scope must reach the same dynamic instance for reductions and related operations. Broadcast selects a value from an invocation identified by a local id. Block read/write perform strided subgroup memory access. Ballot computes a subgroup bitmask from predicates.

## Dependencies
The file depends on SPIR-V base definitions through the surrounding include context. It uses core `SPIRV_Op` plus KHR and Intel vendor op bases, scope attributes, group operation attributes, and type predicates.

## Integration Points
Group reductions use a shared assembly shape: execution scope, group operation, operands, and result type. KHR multiplication reductions use `GroupUniformArithmeticKHR` capability. Intel subgroup block ops integrate with `SPV_INTEL_subgroups` and subgroup buffer block I/O capability. `KHR.SubgroupBallot` integrates with `SPV_KHR_shader_ballot`.

## Risks
Most group reductions set `hasVerifier = 0`, so scope restrictions rely on declarative `SPIRV_ExecutionScopeAttrIs` and shared infrastructure. Uniform control-flow requirements are semantic and cannot be fully represented in local type traits. Intel block read/write pointer element matching is documented but not expressed with a visible custom verifier here. Capability differences between core group ops, KHR uniform arithmetic, and Intel/KHR extensions must be preserved.

## Test/Build Signals
Build should generate op classes for core, KHR, and Intel group operations. Tests should cover parse/print of execution scope and group operation attributes, type matching for scalar/vector reductions, legal scope values, subgroup block pointer/result forms, subgroup ballot fixed result type, and extension/capability availability metadata.
