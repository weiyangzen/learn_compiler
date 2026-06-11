# Research: sources/llvm-project/llvm/test/MC/LoongArch/Macros/macros-li.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Macros/macros-li.s`
Purpose: verifies how `li.w` and `li.d` materialize representative constants using `ori`, `addi.w`, `lu12i.w`, `lu32i.d`, `lu52i.d`, and `bstrins.d`. Important symbols are the handpicked constants that force different decomposition paths, including sign-extension boundaries and sparse 64-bit patterns. Integration role: regression coverage for constant-synthesis heuristics in the macro expander. Risk/study note: it is a curated decision-tree test, not an exhaustive search over constant space.
