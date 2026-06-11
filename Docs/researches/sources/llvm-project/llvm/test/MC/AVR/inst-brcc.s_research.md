# Research: sources/llvm-project/llvm/test/MC/AVR/inst-brcc.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-brcc.s`
Purpose: verifies `brcc` alias parsing, equivalent `brbc 0`, and relocation emission to labels. Important symbol is `bar`; all four branches end up using the same underlying encoding pattern. Risk: primarily alias-canonicalization and relocation-target formatting.
