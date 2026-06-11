# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzba-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzba-valid.s`
Purpose: Positive coverage for basic address-generation instructions in `Zba`.
Important symbols/configuration: Requires `+zba`; tests `sh1add`, `sh2add`, `sh3add`.
Dependencies/integration: Minimal assembler/disassembler smoke test for a small scalar extension.
Risks/study notes: Only register-register forms are covered here.
