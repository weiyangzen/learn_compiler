# Research: sources/llvm-project/llvm/test/MC/ARM/t2-modified-immediate-fixup.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/t2-modified-immediate-fixup.s`
Positive Thumb2 modified-immediate test covering arithmetic/logical instructions and `mov` with constants that use ARM’s rotated/replicated immediate encoding space. It also checks a local label difference `.L2 - .L1` folding to `#4`. This is the main correctness file for symbolic constant evaluation into Thumb2 modified-immediate encodings.
