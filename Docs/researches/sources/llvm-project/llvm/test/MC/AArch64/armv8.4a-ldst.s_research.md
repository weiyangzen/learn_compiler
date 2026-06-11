# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-ldst.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-ldst.s`
Positive encoding and feature-gating coverage for immediate-offset `STLUR*`/`LDAPUR*` families. It verifies accepted offset endpoints, SP forms, zero-offset canonicalization like `[sp]`, and gating by either `+v8.4a` or explicit `+rcpc-immo`, with negative checks when that feature is absent. This is a core assembler regression for RCpc-immediate memory ops; note the file also checks pretty-print normalization rather than just raw bytes.
