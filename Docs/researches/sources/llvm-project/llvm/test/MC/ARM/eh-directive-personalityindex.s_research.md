# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-personalityindex.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-personalityindex.s`
Purpose: positive test for `.personalityindex 0/1/2` on trivial and nontrivial functions, showing when unwind data stays inline versus moves to extab. Important symbols are `pr0`, `pr0_nontrivial`, `pr1`, `pr1_nontrivial`, `pr2`, and `pr2_nontrivial`; integration is selection among `__aeabi_unwind_cpp_pr{0,1,2}` and corresponding relocation/section layout; risk is byte-level specificity.
