# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetTransformInfo.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetTransformInfo.cpp`
Purpose: NVPTX-specific `TargetTransformInfo` implementation for divergence analysis, intrinsic simplification, instruction-cost modeling, vectorization legality, address-space reasoning, and kernel launch-bound collection.

Key symbols/configuration: divergence helpers `readsThreadIndex`, `readsLaneId`, `isNVVMAtomic`, `isSourceOfDivergence`; intrinsic simplification via `convertNvvmIntrinsicToLlvm`, `handleSpaceCheckIntrinsics`; cost hooks `getInstructionCost`, `getArithmeticInstrCost`; vector/legality hooks; `getAssumedAddrSpace`, `collectKernelLaunchBounds`, `getValueUniformity`.

Dependencies/integration: depends on `NVPTXSubtarget`, `NVPTXTargetLowering`, `NVVMProperties`, LLVM instcombine hooks, and NVPTX address-space definitions. Returned from `NVPTXTargetMachine::getTargetTransformInfo()`.

Risks: large intrinsic simplification table must stay semantically aligned with FTZ/denormal behavior and NVVM intrinsic contracts. Divergence reasoning is conservative and intentionally over-approximates calls, atomics, and many loads.

Study notes: this file is where many generic optimizer decisions become NVPTX-aware. The intrinsic conversion logic is especially valuable for understanding how NVVM intrinsics are normalized back into generic LLVM IR.
