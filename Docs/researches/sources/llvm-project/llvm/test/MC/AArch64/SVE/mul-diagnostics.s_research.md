# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/mul-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mul-diagnostics.s`
Purpose: negative coverage for both immediate and predicated vector `mul`. It fixes signed immediate bounds `[-128,127]`, requires tied destination/source operands in destructive forms, enforces restricted predicates, and rejects predicated `movprfx` before immediate `mul`. Study note: this file mixes generic SVE constraints with the special prefix rule for immediate multiplication.
