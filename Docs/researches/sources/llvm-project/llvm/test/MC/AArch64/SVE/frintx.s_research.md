# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frintx.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintx.s`
Purpose: positive encode/decode/MOVPRFX coverage for `frintx`. Important symbols: three widths, standard SVE/SME/unknown checks. Integration role: preserves MC behavior for round-to-integral-exact-style variant. Risks/study notes: differences from `frinti`/`frintz` live only in opcode bytes.
