# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsCallLowering.h

Source group: `group-006533-91ba00865889`
Grouped report: `Docs/researches/groups/group-006533-91ba00865889_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsCallLowering.h`
- Purpose: declaration of the MIPS GlobalISel `CallLowering` subclass.
- Important symbols:
  - `MipsCallLowering(const MipsTargetLowering &TLI)`.
  - Overrides: `lowerReturn`, `lowerFormalArguments`, `lowerCall`.
- Dependencies:
  - LLVM GlobalISel `CallLowering` base class.
  - Forward declaration of `MipsTargetLowering`.
- Integration role: public entry point that the MIPS target hooks into GlobalISel with.
- Risks:
  - No extra policy here; behavior lives entirely in the `.cpp`.
- Study notes:
  - Use this as the map of externally visible lowering hooks, then read the implementation file.
