# Research: sources/llvm-project/llvm/unittests/Target/AArch64/AArch64SelectionDAGTest.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AArch64/AArch64SelectionDAGTest.cpp`
- Purpose: broad AArch64 `SelectionDAG` unit coverage for bit knowledge, sign-bit inference, splat/repetition detection, scalable-vector type legalization, metadata propagation on `ReplaceAllUsesWith`, FP-class reasoning, and various AArch64-specific DAG opcodes.
- Important symbols/config: fixture `AArch64SelectionDAGTest` builds a minimal AArch64 module/function, enables `+sve`, creates `TargetMachine`, `MachineFunction`, and initialized `SelectionDAG`; helper wrappers expose `getTypeAction` and `getTypeToTransformTo`.
- Dependencies/integration: exercises generic `SelectionDAG` APIs plus AArch64-specific opcodes from `AArch64ISD`; relies on target init, asm parsing, `OptimizationRemarkEmitter`, `MachineMemOperand` range metadata, and `KnownBits`/`KnownFPClass`.
- Risks/study notes: many tests lock in current conservative behavior for SVE/scalable vectors and freeze-handling; good map for where generic DAG analysis is expected to understand target pseudos like `MOVI*`, `VASHR`, `UADDO_CARRY`, `USUBO_CARRY`, and scalable-vector legalization boundaries.
