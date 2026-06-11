# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/orn.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orn.s`
Purpose: positive encoding/disassembly checks for immediate `orn` aliases that canonicalize to `orr` with complemented immediates, predicate `orn`, and a MOVPRFX-compatible vector case. Study note: this file is mainly about alias normalization rather than raw mnemonic preservation.
