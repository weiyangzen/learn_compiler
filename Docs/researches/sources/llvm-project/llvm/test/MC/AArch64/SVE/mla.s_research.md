# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/mla.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mla.s`
Purpose: positive encoding coverage for `mla` across four element widths plus MOVPRFX-compatible destructive use. Risk/study note: compare with `mad.s` and `mls.s`; these files mainly differ by opcode field while sharing operand constraints.
