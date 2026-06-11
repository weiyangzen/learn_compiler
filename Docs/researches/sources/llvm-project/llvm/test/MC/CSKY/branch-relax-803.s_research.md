# Research: sources/llvm-project/llvm/test/MC/CSKY/branch-relax-803.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/branch-relax-803.s`
Purpose: similar branch-relaxation coverage for CK803, including `jbsr`. Important aspect is the much larger 60000-`nop` gap forcing long-range expansion; integration is relaxation for call/branch forms, with risk around fall-through rethreading and long-distance displacement handling.
