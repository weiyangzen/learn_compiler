# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/decp-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/decp-diagnostics.s`
Negative coverage for `decp`, checking destination register classes (`x` scalar or typed `z` forms only), valid typed predicate operands, and a special predicated-MOVPRFX unpredictability diagnostic. This file is important because it distinguishes plain predicate registers from typed ones more sharply than many neighboring tests.
