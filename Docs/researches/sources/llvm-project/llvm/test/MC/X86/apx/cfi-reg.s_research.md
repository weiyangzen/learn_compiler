# Research: sources/llvm-project/llvm/test/MC/X86/apx/cfi-reg.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/cfi-reg.s`
- Purpose: Verifies `.cfi_offset` numeric register ids `130..145` print back as APX `%r16`..`%r31` in emitted assembly for x86_64 ELF.
- Important details: Dependency is `llvm-mc -triple x86_64-pc-linux-gnu` plus `FileCheck`, with no encoding checks because this exercises CFI register-name mapping rather than instruction emission. Integration-wise it protects DWARF/CFI register tables for APX; risk is silent unwind/debug breakage if numbering drifts.
