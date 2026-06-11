# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lsrr.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsrr.s`
Purpose: positive encoding coverage for `lsrr` across `.b/.h/.s/.d` plus MOVPRFX-compatible destructive sequences. Risk: the file is compact, so any accidental aliasing or opcode collision with `lslr`/`lsr` is likely to show up here quickly.
