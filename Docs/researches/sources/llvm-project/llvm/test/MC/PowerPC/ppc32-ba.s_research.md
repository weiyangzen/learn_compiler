# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc32-ba.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc32-ba.s`
Positive encoding test that absolute branch `ba` accepts large and negative immediates in 32-bit mode. It mostly validates range/sign handling in parser plus encoder for absolute 24-bit branch targets.
