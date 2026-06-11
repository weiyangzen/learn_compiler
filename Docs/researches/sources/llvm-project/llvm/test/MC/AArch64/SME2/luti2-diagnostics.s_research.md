# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/luti2-diagnostics.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/luti2-diagnostics.s`
This diagnostics suite locks down `luti2` lane bounds, vector-list size/alignment, and valid element suffixes for both scalar destinations (`zN.{b,h,s}`) and grouped destinations (`{z..}` of size 2 or 4). The lane range changes with operand shape, which is the key semantic constraint this file preserves. It integrates with the special `zt0` lookup-table operand class and is sensitive to both parser wording and operand-class factoring.
