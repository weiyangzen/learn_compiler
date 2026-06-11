# Research: sources/llvm-project/llvm/test/MC/COFF/cv-inline-linetable-unlikely.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/cv-inline-linetable-unlikely.s`
Tests discontiguous inlined code ranges when unlikely blocks are laid out separately, expecting multiple `S_INLINESITE` annotations. It is important for accurate debug stacks in optimized code with cold blocks.
