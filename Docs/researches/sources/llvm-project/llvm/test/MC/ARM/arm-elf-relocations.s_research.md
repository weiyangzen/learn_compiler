# Research: sources/llvm-project/llvm/test/MC/ARM/arm-elf-relocations.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-elf-relocations.s`
- Purpose/config: positive ELF relocation emission for `R_ARM_ABS8`, `R_ARM_ABS16`, and `R_ARM_SBREL32`.
- Key coverage/integration/risk: shows additive expressions with symbol plus bias and case-insensitive `sbrel/SBREL`; directly relevant to object-format correctness.
