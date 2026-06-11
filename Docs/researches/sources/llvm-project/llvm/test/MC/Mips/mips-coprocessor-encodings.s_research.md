# Research: sources/llvm-project/llvm/test/MC/Mips/mips-coprocessor-encodings.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-coprocessor-encodings.s`
- Purpose: checks COP0/COP2 transfer encodings on MIPS64, including defaulting the select field to zero.
- Important symbols/config: covers `dmtc0/mtc0/dmfc0/mfc0` and `dmtc2/mtc2/dmfc2/mfc2`, each with explicit select `2` and omitted select.
- Integration/risk/study notes: small but useful for operand-default behavior in coprocessor transfer syntax.
