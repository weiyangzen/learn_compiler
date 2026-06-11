# Research: sources/llvm-project/llvm/test/MC/AArch64/arm-btie.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm-btie.s`
- Purpose: alias-printing test for `bti`/`bti r`/`hint #32` under `+btie`, `+bti`, and no feature.
- Important symbols/configuration: with `+btie`, the preferred printed alias is `bti r`; with only `+bti`, it prints plain `bti`; without feature support it disassembles as `hint #32`.
- Dependencies/integration: assembler/disassembler alias selection driven by feature bits.
- Risks/study notes: same encoding has three textual presentations depending on enabled architectural knowledge, making this a useful printer-behavior reference.
