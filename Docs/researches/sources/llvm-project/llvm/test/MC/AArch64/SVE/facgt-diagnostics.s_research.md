# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/facgt-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/facgt-diagnostics.s`
Negative counterpart for `facgt`, with the same invalid `.b` predicate-result and unexpected floating-literal checks plus movprfx restrictions. It keeps parser behavior aligned across the absolute-compare instruction family.
