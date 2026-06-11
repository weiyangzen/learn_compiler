# Research: sources/llvm-project/llvm/unittests/Target/SPIRV/SPIRVGlobalRegistryTests.cpp

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/SPIRV/SPIRVGlobalRegistryTests.cpp`
Purpose: validates `SPIRVGlobalRegistry` helper behavior around aggregate-type detection, stale state cleanup, and reserved-register freezing during lowering. Important symbols are `makeTypeInstr`, `SPIRVGlobalRegistry::isAggregateType`, `addDeducedElementType`/`findDeducedElementType`, `createSPIRVPrepareFunctionsPass`, and `SPIRVTargetLowering::finalizeLowering`. Dependencies include full SPIR-V target machine/subtarget/instr-info stack, machine IR builders, and legacy pass manager. Integration role: tests cross-function and cross-`MachineFunction` backend state management, not just local instruction properties. Risk/study note: `FinalizeLoweringFreezesAcrossAliasedMFs` targets a lifetime/aliasing regression class where reused `MachineFunction` storage could lose frozen reserved-reg state.
