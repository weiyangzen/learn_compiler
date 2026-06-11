# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslt.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smlslt.s`
Legal-form encoding/disassembly test for `smlslt` under SVE2/SME, with explicit unknown disassembly when SVE2 is disabled. It verifies direct and indexed operand forms plus `movprfx` sequencing, and is mainly risky only because opcode bytes and disassembly spelling are pinned exactly.
