# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZCopyPhysRegs.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZCopyPhysRegs.cpp`
Purpose: late machine-function pass that rewrites problematic physical-register `COPY` patterns into target instructions before register allocation finalization. Important symbols: for `CC` or access-register sources copied to virtual regs, inserts `IPM` or `EAR`; for virtual-to-access-register copies, inserts `SAR` after retargeting through a temporary GPR virtual. Dependencies/integration: uses `SystemZInstrInfo`, `MachineRegisterInfo`, debug-value substitution, and is exposed via `createSystemZCopyPhysRegsPass`. Risks/study notes: pass assumes only certain special registers need intervention; missing cases would survive until `copyPhysReg()` and may become unimplementable.
