# Research: sources/llvm-project/llvm/lib/Target/Sparc/LeonPasses.h

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/LeonPasses.h`
- Purpose: declarations for LEON-specific machine passes and the small common base class.
- Important symbols: `LEONMachineFunctionPass`, `ErrataWorkaround`, `InsertNOPLoad`, `DetectRoundChange`, `FixAllFDIVSQRT`.
- Dependencies/integration: exposes `SparcSubtarget`, `TargetInstrInfo`, and `TargetRegisterInfo` usage to implementation files; pass IDs are declared here.
- Risks/study notes: `LEONMachineFunctionPass` carries a `UsedRegisters` vector and `LAST_OPERAND` constant, but the visible implementations in this prompt do not use them much, so broader use may live elsewhere.
