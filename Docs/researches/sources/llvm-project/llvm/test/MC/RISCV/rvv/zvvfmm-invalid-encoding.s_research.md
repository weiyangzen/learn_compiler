# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvfmm-invalid-encoding.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvfmm-invalid-encoding.s`
Purpose: Decoder negative test for reserved masked encoding in `Zvvfmm`.
Important symbols/configuration: Under `+experimental-zvvfmm`, raw `.insn 0x4, 0x51421457` must disassemble as `<unknown>`, not `vfmmacc.vv`.
Dependencies/integration: Exercises disassembler decode tables directly, bypassing assembler parsing.
Risks/study notes: This guards a reserved `vm=0` encoding hole for non-widening `vfmmacc.vv`; essential for decoder correctness, not just assembler validation.
