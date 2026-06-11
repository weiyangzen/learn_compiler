# Research: sources/llvm-project/llvm/test/MC/Mips/mips-data-directives.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-data-directives.s`
- Purpose: validates MIPS data directive assembly and relocation emission for labeled data references.
- Important symbols/config: `.word/.dword/.hword` of constants and then of `label`; checks emitted `.data` bytes and relocation section `.rel.data` for `R_MIPS_32`, `R_MIPS_64`, `R_MIPS_16`.
- Integration/risk/study notes: good reference for how directive aliases map to object contents and relocation types.
