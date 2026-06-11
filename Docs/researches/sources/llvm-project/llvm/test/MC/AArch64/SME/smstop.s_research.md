# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/smstop.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smstop.s`
- Purpose: positive tests for `smstop`.
- Important symbols/config: covers no-operand, `sm`, `za`, and uppercase spellings.
- Dependencies/integration: same assemble/disassemble behavior as `smstart.s`, including success without explicit `+sme` in one check path.
- Risks/study notes: together with `smstart.s`, this documents canonical lowercase disassembly and fixed system encodings.
