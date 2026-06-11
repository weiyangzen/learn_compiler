# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/smopa-64.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smopa-64.s`
- Purpose: positive tests for 64-bit `smopa` using halfword inputs into `za?.d`.
- Important symbols/config: requires `-mattr=+sme-i16i64`; sources are `z?.h`, accumulators `za?.d`.
- Dependencies/integration: specifically exercises the separate SME i16i64 feature bit in assembler and disassembler.
- Risks/study notes: this file proves the feature split between base SME and the i16i64 extension.
