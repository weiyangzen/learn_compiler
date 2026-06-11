# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsInstrInfo.h

Source group: `group-006536-1aeb971ac8bd`
Grouped report: `Docs/researches/groups/group-006536-1aeb971ac8bd_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstrInfo.h`
Purpose: Declares the MIPS-specific `TargetInstrInfo` interface and the abstract hooks subclasses must fill for ISA variants such as MIPS16 and standard encoding.

Important symbols/configuration:
- Core class: `MipsInstrInfo : public MipsGenInstrInfo`.
- State: `Subtarget`, `UncondBrOpc`.
- Branch classification enum: `BranchType` with `BT_None`, `BT_NoBranch`, `BT_Uncond`, `BT_Cond`, `BT_CondUncond`, `BT_Indirect`.
- Public API includes branch analysis/editing, hazard queries, compact-branch selection, size calculation, stack load/store wrappers, opcode morphing (`genInstrWithNewOpc`), verification, target-flag serialization, and loaded-value description.
- Abstract hooks: `getOppositeBranchOpc`, `storeRegToStack`, `loadRegFromStack`, `adjustStackPtr`, `getAnalyzableBrOpc`.
- Namespace `Mips::FClassMask` defines floating-point classification bitmasks.

Dependencies/integration:
- Pulls in generated instruction declarations via `MipsGenInstrInfo.inc`.
- The abstract methods are implemented by concrete subtarget-specific instruction info classes created through `createMips16InstrInfo` and `createMipsSEInstrInfo`.
- C++ implementation in `MipsInstrInfo.cpp` matches these declarations closely.

Risks:
- API surface mixes generic TII concerns with MIPS-specific hazard and compact-branch handling; changes need coordination with both subclass implementations and TableGen opcode/property definitions.
- `BT_Indirect` comment has a typo (“indirct”), harmless but signals older code.
- Wrapper overloads for stack slot access ignore `VReg`/`SubReg` and delegate to offset-based virtuals; subclass semantics need to preserve expectations.

Study notes:
- This header is the best map of what behavior lives in C++ versus TableGen.
- The two key seams are branch handling and stack/register movement; most other target behavior is inherited or generated.
- `FClassMask` is the only visible FP ABI-ish constant set here; actual FP instruction semantics live in `MipsInstrFPU.td`.
