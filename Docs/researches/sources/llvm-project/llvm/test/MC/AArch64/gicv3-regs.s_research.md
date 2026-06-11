# Research: sources/llvm-project/llvm/test/MC/AArch64/gicv3-regs.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/gicv3-regs.s`
Purpose: positive encoding coverage for a large set of GICv3 and virtual interrupt controller system registers. Key symbols are ICC_* and ICH_* `mrs/msr` forms including LR banks; integration is sysreg name tables and encoding fields, with risk around alias spelling and bank index encoding.
