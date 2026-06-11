# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCCodeEmitter.cpp

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCCodeEmitter.cpp`
Core encoder from `MCInst` to bytes plus fixups. It expands several pseudos during emission (`PseudoCALL*`, `PseudoTAIL`, `PseudoJump`, `PseudoAddTPRel`, long conditional branches, Qualcomm long-branch pseudos, `PseudoTLSDESCCall`), writes 16/32/48/64-bit instruction encodings, computes operand encodings and immediate/fixup mappings, and marks linker-relaxable fixups based on features and exact-assembly mode. Dependencies are extensive: `RISCVBaseInfo`, `RISCVFixupKinds`, `RISCVMCAsmInfo` specifiers, generated `RISCVGenMCCodeEmitter.inc`, endian writers, and `MCInstrInfo`. Risks are high because correctness depends on matching instruction format (`RISCVII::getFormat`) to fixup kind, pseudo expansion sizes to TableGen sizes, and relaxation eligibility to linker/backend expectations.
