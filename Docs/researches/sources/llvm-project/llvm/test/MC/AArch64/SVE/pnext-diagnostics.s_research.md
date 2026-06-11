# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/pnext-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/pnext-diagnostics.s`
Purpose: negative matcher coverage for `pnext`. It rejects suffixed controlling predicates and enforces tied destination/source predicate operands. Study note: this mirrors `pfirst-diagnostics.s` but for the next-active-lane iterator.
