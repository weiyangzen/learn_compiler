# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterInfo.h

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterInfo.h`
Declares the abstract MIPS `TargetRegisterInfo` specialization, including hooks every concrete register-info class must provide (`intRegClass`, `eliminateFI`) and the public frame/register APIs consumed by the rest of the backend. It is a thin interface layer, but it is important because it separates shared MIPS policy from subtarget-specific frame-index elimination mechanics.
