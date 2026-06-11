# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVCallingConv.td

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVCallingConv.td`
- Purpose: TableGen source for callee-saved register sets used across ABI variants, interrupt handlers, vector-enabled variants, and RVE reductions.
- Important symbols: `CSR_ILP32E_LP64E`, `CSR_ILP32_LP64`, FP variants, vector-augmented variants, `CSR_Interrupt*`, `CSR_RT_MostRegs`, `CSR_NoRegs`, `CSR_IPRA`.
- Dependencies: TableGen `CalleeSavedRegs`, register naming sequences, and RISC-V register classes/names generated elsewhere.
- Integration role: feeds generated register-mask/preservation data used by register info and prologue/epilogue logic; the comment notes `CSR_NoRegs` is needed by `RISCVRegisterInfo::getNoPreservedMask()`.
- Risks: this file is ABI-critical despite its simplicity; wrong inclusion/subtraction of vector or FP regs changes save/restore contracts. Interrupt/RVE variants are especially easy to get subtly wrong.
- Study notes: despite the filename, this file is about preserved-register sets, not full argument-lowering rules; those live in `RISCVCallingConv.cpp`.
