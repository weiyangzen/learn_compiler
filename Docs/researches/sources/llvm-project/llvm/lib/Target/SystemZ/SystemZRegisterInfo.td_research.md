# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZRegisterInfo.td

Source group: `group-006595-0a904b268f08`
Grouped report: `Docs/researches/groups/group-006595-0a904b268f08_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZRegisterInfo.td`

- Purpose: defines SystemZ physical registers, subregister indices, register classes, allocation orders, operand wrappers, and typed register aliases for TableGen-generated register info.
- Important symbols/configuration: subregs `subreg_l32`, `subreg_h32`, `subreg_l64`, `subreg_h64`, composed subregs `subreg_lh32`/`subreg_ll32`; generic `SystemZRegClass` multiclass adds parser/renderer and XPLINK alternate allocation orders; GPR hierarchy (`GPR32`, `GPR64`, `GPR128`) with register defs `R*L/H/D/Q`; register classes `GR32`, `GRH32`, `GR64`, `GRX32`, `GR128`, `ADDR32/64/128`; FPR/VR definitions and classes (`FP16/32/64/128`, `VR16/32/64/128`, `VF128`); special classes `CCR`, `FPCRegs`, `AR32`, `CR64`; `TypedReg` records simplify instruction defs.
- Dependencies: feeds generated files like `SystemZGenRegisterInfo.inc` and is consumed by instruction/pattern/scheduling TableGen sources. Depends on subtarget query `S.isTargetXPLINK64()` for alternate allocation order selection and on hardware-mode-specific `RegInfoByHwMode`.
- Integration role: this is the structural register model for the whole target. It defines aliasing/subregister topology, allocatability, ABI-relevant ordering, DWARF numbering, and vector-vs-FPR overlap.
- Risks: SystemZ has overlapping low/high 32-bit GPR views and vector/FPR sharing, so wrong subreg ordering or alt-order lists can corrupt allocation, copy legality, or debug numbering. `GRX32` is especially delicate because it merges low and high halves only when the high-word facility is available.
- Study notes: read the register families in order: GPRs, FPRs, vectors, then special regs. The comments about spill/allocation order are valuable because later RA heuristics in C++ assume this structure.
