# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/smopa-32.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smopa-32.s`
- Purpose: positive tests for 32-bit accumulating signed outer-product `smopa za?.s, ..., z?.b, z?.b`.
- Important symbols/config: gated by `+sme`; covers multiple ZA tiles, predicates, and byte source register combinations.
- Dependencies/integration: encoder/disassembler round-trip and SME gating.
- Risks/study notes: valid accumulator tiles for `.s` are `za0-za3`, a rule enforced by the diagnostics companion.
