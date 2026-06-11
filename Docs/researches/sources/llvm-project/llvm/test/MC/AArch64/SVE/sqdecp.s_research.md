# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecp.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecp.s`
Positive `sqdecp` coverage; it shows scalar forms parameterized by predicate element size and vector forms where bare `p0` canonicalizes to `p0.h/.s/.d` based on destination width. This file is important for disassembly canonicalization around predicate width inference.
