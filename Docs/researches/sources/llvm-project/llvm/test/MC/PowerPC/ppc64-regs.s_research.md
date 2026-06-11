# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-regs.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-regs.s`
Purpose: verifies CFI register-name parsing for PPC64 GPRs, FPRs, LR/CTR/VRSAVE, CR fields, and vector registers. Important symbols/configuration are purely directive-based: `.cfi_startproc`, many `.cfi_offset` directives, and FileCheck against the printed canonical register names. Integration role: assembler-level DWARF register mapping coverage. Risk/study note: the repeated `r22`/`f22`/`v22` lines look intentional in the test text and effectively ensure parsing does not assume monotonic unique registers.
