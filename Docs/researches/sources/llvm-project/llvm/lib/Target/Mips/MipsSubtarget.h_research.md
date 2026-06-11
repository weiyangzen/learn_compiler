# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSubtarget.h

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSubtarget.h`
- Purpose: declares the full MIPS subtarget state and public capability/query API.
- Important symbols/config: large feature state includes ISA revision, endian, ABI/FP mode, microMIPS/MIPS16, DSP/MSA/CRC/Virt/GINV, long calls, XGOT, compact branches, stack alignment, and GlobalISel helper ownership; also exposes `CompactBranchPolicy`.
- Dependencies/integration: extends generated `MipsGenSubtargetInfo`; used pervasively across MIPS lowering, scheduling, object emission, and pass configuration via numerous `has*`, `is*`, and policy accessors.
- Risks/study notes: many booleans encode subtly overlapping concepts (`IsFP64bit`, `UseOddSPReg`, `IsFPXX`, `InMips16HardFloat`, `UseCompactBranches`). This header is best read alongside the `.cpp` constructor for actual invariant enforcement.
