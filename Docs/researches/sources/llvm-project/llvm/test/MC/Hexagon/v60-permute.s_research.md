# Research: sources/llvm-project/llvm/test/MC/Hexagon/v60-permute.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-permute.s`
HVX v60 permutation coverage focused on `vpack`, `vpacke/o`, `vunpack`, `vdeal`, and `vshuff` unary forms. Important symbols are packed lane-width transformations (`.b`, `.h`, `.uh`, `.w`), making it useful for result-type intuition as well as encoding regression. Risk is packed-width confusion; study output lane types carefully.
