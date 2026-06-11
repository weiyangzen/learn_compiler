# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1b.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1b.s`
Main positive `st1b` test; it covers scalar-base forms across `.b/.h/.s/.d`, explicit vector-list spellings, `mul vl` addressing, and scalar+scalar register-offset addressing. It integrates as the core byte-store encoding/disassembly matrix, while the SVE-only file handles streaming-incompatible variants.
