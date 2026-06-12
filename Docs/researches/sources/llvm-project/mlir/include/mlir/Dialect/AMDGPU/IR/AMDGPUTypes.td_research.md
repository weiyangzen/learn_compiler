# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/IR/AMDGPUTypes.td

## Purpose
Defines AMDGPU dialect TableGen type definitions for tensor data movement descriptors and LDS barrier state.

## Important APIs/data structures
`AMDGPU_Type` is the local `TypeDef` base. `AMDGPU_TDMBaseType`, `AMDGPU_TDMGatherBaseType`, `AMDGPU_TDMDescriptorType`, and `AMDGPU_DsBarrierStateType` are generated as dialect types. The base/gather types carry element/index type parameters and builder snippets; `DsBarrierState` implements `MemRefElementTypeInterface`.

## Control flow
There is no runtime control flow. TableGen emits C++ declarations/definitions, parsers, printers, builders, and verifier hooks from the type records.

## Dependencies
Includes AMDGPU dialect base definitions, `AttrTypeBase.td`, and builtin type interfaces.

## Integration points
The TDM types are intended for AMDGPU tensor data movement ops such as descriptor construction. `DsBarrierState` integrates with memref element typing for in-LDS barrier state values.

## Risks
`TDMGatherBase` has `genVerifyDecl = 1`, so missing or inconsistent C++ verifier implementation would break generated declarations. Opaque types make semantic correctness depend on operation verifiers and lowering.

## Test/build signals
Build coverage comes from AMDGPU dialect TableGen generation. IR parser/printer tests should cover mnemonics such as `tdm_base`, `tdm_gather_base`, and `ds_barrier_state`, including gather verifier failures.
