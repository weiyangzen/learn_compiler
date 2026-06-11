# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzcb-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcb-valid.s`
Purpose: Positive coverage for `Zcb` compressed bit-manipulation and memory instructions, including alias compression.
Important symbols/configuration: Requires `+m,+zbb,+zba,+zcb`; covers `c.zext/sext`, `c.not`, `c.mul`, compressed byte/halfword loads/stores, and aliasing from base mnemonics like `mul`, `sext.*`, `andi`, `xori`, `lh/lbu/lhu/sb/sh`.
Dependencies/integration: Tests both native compressed mnemonics and automatic compression of canonical scalar instructions by the assembler/disassembler pipeline.
Risks/study notes: This file is valuable for alias/compression study. Feature diagnostics also show combined requirements, e.g. `c.sext.b` needs both `Zbb` and `Zcb`.
