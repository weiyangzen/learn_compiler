# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSubtarget.cpp

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSubtarget.cpp`
- Purpose: constructs and validates MIPS subtarget state, wires SelectionDAG/GlobalISel helpers, and implements subtarget policy hooks.
- Important symbols/config: defines CLI flags like `mips-compact-branches`, `mips-mixed-16-32`, `mips-os16`, `mips16-hard-float`, `mips16-constant-islands`, `mgpopt`; constructor performs extensive legality checks for ABI/ISA/ASE combinations and emits warnings/fatal errors for unsupported mixes.
- Dependencies/integration: initializes `InstrInfo`, `FrameLowering`, `TargetLowering`, `MipsSelectionDAGInfo`, `MipsCallLowering`, `MipsLegalizerInfo`, `MipsRegisterBankInfo`, and instruction selector; queried by `MipsTargetMachine` for scheduling, ABI behavior, codegen mode, and libcall lowering.
- Risks/study notes: this is the main policy hub, with many feature interlocks and warning-once statics. Study constructor validation order and `initializeSubtargetDependencies()` to understand which invariants are guaranteed before later passes run.
