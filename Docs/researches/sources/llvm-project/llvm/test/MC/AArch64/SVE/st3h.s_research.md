# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st3h.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3h.s`
Positive regression for `st3h` encoding/disassembly, including standard contiguous triples and a wraparound list `{ z31.h, z0.h, z1.h }`. That wraparound case is the important extra symbol here: it proves MC accepts and encodes modulo-32 sequential lists, a detail with real decoder/pretty-printer risk.
