# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSetMachineRegisterFlags.cpp

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSetMachineRegisterFlags.cpp`
- Purpose: late machine pass that marks certain MIPS machine instructions with `MachineInstr::NoSWrap` based on floating-point condition-code register class usage.
- Important symbols/config: scans each `MachineBasicBlock`; for microMIPS R6 compare opcodes in the range `CMP_AF_D_MMR6`..`CMP_UN_S_MMR6`, and for `COPY` / `INSERT_SUBREG`, it checks whether the relevant virtual register belongs to `Mips::FGR64CCRegClass`, then sets `NoSWrap`.
- Dependencies/integration: depends on `MipsInstrInfo`, `MipsSubtarget`, `MachineRegisterInfo`; registered in `LLVMInitializeMipsTarget` and added in `MipsPassConfig::addPreRegAlloc`.
- Risks/study notes: `Modified` is never set to `true`, so the pass reports no changes even when flags are mutated; opcode-range checks are brittle and rely on enum ordering.
