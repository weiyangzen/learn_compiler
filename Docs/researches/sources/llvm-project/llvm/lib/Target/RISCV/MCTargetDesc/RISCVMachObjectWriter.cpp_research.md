# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMachObjectWriter.cpp

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMachObjectWriter.cpp`
Mach-O counterpart to the ELF writer, with much more relocation bookkeeping. It classifies fixups into Mach-O relocation types, handles `%got_hi`, `%hi/%lo`, branch/jal relocations, implements the tricky `%pcrel_lo` retargeting to the corresponding AUIPC symbol via `getPCRelHiFixup`, emits addend relocations when inline immediates cannot carry the full offset, and enforces Darwin-specific rules about local relocations, atom bases, debug sections, and forbidden section targets. Dependencies are `RISCVFixupKinds`, `RISCVMCAsmInfo` specifiers, Mach-O relocation formats, and assembler/fragment APIs. This is a high-risk file: relocation correctness depends on many Darwin-specific invariants and on split-relocation handling between AUIPC and dependent instructions.
