# Research: sources/llvm-project/llvm/test/MC/X86/avx-vnni-int16-32-intel.s

Source group: `group-006966-f2e08ce374cc`
Grouped report: `Docs/researches/groups/group-006966-f2e08ce374cc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx-vnni-int16-32-intel.s`
Purpose: Intel-syntax version of the 32-bit AVX-VNNI-INT16 encoding matrix. Important coverage mirrors the AT&T file exactly, using Intel memory spellings and operand order while keeping the same six dot-product mnemonic families and `xmm`/`ymm` width splits. Dependencies/configuration add `-x86-asm-syntax=intel -output-asm-variant=1` to the same `llvm-mc`/`FileCheck` flow. Integration role: confirms the Intel parser/printer path selects the same encodings for these easily-confused VNNI mnemonics. Risks/study notes: best read side-by-side with the AT&T file; it is mainly a syntax-path regression, not new instruction coverage.
