# Research: sources/llvm-project/llvm/test/MC/PowerPC/modern-aix-as.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/modern-aix-as.s`
Feature-gating test for instructions only accepted with `+modern-aix-as`, on both ELF-like and XCOFF-like PPC targets. Important mnemonics are `mtudscr`, `mfudscr`, and `xxspltd`; the study point is that acceptance is keyed off an assembler-mode feature, not purely architecture.
