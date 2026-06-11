# Research: sources/llvm-project/llvm/test/MC/COFF/cv-loc-unreachable-2.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/cv-loc-unreachable-2.s`
Purpose: regression for `.cv_loc` handling when inline-covered code has unreachable/end-of-function regions and unrelated code later in the same section. Important symbols are `_callit`, inlinee type `4098`/`do_exit`, `Ltmp0..Ltmp2`, `.cv_inline_linetable`, extra trailing `retl` in a second `.text`, and `llvm-pdbutil dump -il -symbols`; risk is negative label-difference/assertion bugs when a `.cv_loc` binds tightly to the next instruction.
