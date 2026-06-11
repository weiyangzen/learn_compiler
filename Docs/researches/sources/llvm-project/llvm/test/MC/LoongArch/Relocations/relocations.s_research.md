# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relocations.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relocations.s`
Purpose: catalog test for a large set of LoongArch relocation specifiers, verifying both assembly printer spelling and object relocation kinds. It covers data relocations, branch relocations, absolute/PC/GOT/TLS/TLS-desc families, relaxed TLS-LE forms, `pcaddi`-based specifiers, and vector/fp memory ops using `%pc_lo12`. Role: this is the broadest relocation surface regression in the subset. Risk/study note: because it is breadth-first, it usually catches table/plumbing regressions, not layout-dependent behavior.
