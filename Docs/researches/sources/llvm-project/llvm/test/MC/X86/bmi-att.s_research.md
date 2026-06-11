# Research: sources/llvm-project/llvm/test/MC/X86/bmi-att.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/bmi-att.s`
Purpose: MC encoding test for BMI1/BMI2 instructions in AT&T syntax on x86-64. Important symbols/config: unary bit ops (`blsmsk*`, `blsi*`, `blsr*`), ternary ops (`andn*`, `bextr*`, `bzhi*`, `pext*`, `pdep*`, `mulx*`, `shlx*`, `sarx*`, `shrx*`), and immediate `rorx*`. Integration role: checks VEX-based BMI encodings for reg/reg and mem/reg forms, especially operand order for ternary instructions; risk/study note: no feature gating flags are present here, so this is purely encoder acceptance.
