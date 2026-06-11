# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsw.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsw.s`
Purpose: positive encode/decode coverage for `ld1rsw` into `{ z?.d }` with immediate offsets up to `#252`. Important symbols: shared SVE/SME acceptance and canonical list printing. Integration role: regression guard for the signed replicated word-load opcode. Risks/study notes: primarily an encoding anchor.
