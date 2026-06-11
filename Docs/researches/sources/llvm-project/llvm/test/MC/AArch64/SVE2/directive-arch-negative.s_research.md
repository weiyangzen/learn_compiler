# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-arch-negative.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-arch-negative.s`
Negative test for `.arch` feature toggling, proving that `+no...` modifiers disable previously enabled SVE2/SVE extension subsets. It integrates assembler directive parsing with feature-gated instruction acceptance; the main study point is that compound extensions like `sve2-aes` still boil down to lower-level requirements such as `sve-aes`.
