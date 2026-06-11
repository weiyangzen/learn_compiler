# Research: sources/llvm-project/llvm/test/MC/AArch64/cold.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/cold.s`
Purpose: checks Darwin `.cold` marks a function symbol with the expected flag in `llvm-readobj`. Key symbol is `cold_func` in `__text`; integration is Mach-O symbol attribute emission, with risk around section-vs-symbol flag placement.
