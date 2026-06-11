# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/msb-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/msb-diagnostics.s`
Purpose: negative matcher coverage for predicated ternary `msb`. It only enforces restricted predicates and matching element widths. Study note: `msb` shares the same operand discipline as `mla/mls/mad`.
