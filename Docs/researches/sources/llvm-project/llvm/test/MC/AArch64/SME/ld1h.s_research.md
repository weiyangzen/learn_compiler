# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ld1h.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1h.s`
- Purpose: positive assembler/disassembler coverage for halfword tile loads.
- Important symbols/config: horizontal and vertical forms, brace/no-brace aliases, `[xN, xM, lsl #1]`, `[sp]`.
- Dependencies/integration: common LLVM MC/FileCheck pipeline.
- Risks/study notes: only `za0-za1` are valid for `.h`; encoding differences between horizontal and vertical again appear as a single orientation bit.
