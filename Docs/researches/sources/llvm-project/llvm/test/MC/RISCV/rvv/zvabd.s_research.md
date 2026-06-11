# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvabd.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvabd.s`
Purpose: Positive coverage for the Vector Absolute Difference extension.
Important symbols/configuration: Requires `+v,+experimental-zvabd`; covers `vabs.v`, signed/unsigned `vabd.vv`, and widening `vwabda/vwabdau`, masked and unmasked.
Dependencies/integration: Confirms assembler, disassembler, and feature gating for `Zvabd` on `riscv32`.
Risks/study notes: `vabs.v` lives in the same extension family as binary absolute-difference ops, so the file documents that grouping. Mask-bit differences are explicit in encoding bytes.
