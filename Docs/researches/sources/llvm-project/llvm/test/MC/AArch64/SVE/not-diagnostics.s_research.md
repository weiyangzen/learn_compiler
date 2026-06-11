# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/not-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/not-diagnostics.s`
Purpose: negative coverage for vector `not` with restricted predicates and element-width matching. It rejects `p8/m` and mismatched source/destination suffixes. Study note: vector `not` shares unary predicated rules with `neg`, unlike predicate `not` which is a separate family.
