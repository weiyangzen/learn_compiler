# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/directive-arch.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/directive-arch.s`
A focused directive test for `.arch armv9-a+sme2` and `.arch armv9-a+nosme2`. It proves that the architecture directive alone enables SME2 parsing for a following `add za.s[...]` instruction and that disassembly canonicalizes to include `vgx2`. Integration role is feature-state plumbing rather than opcode coverage. Risk is minimal but important: assembler directive handling must correctly toggle extension state mid-file.
