# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/punpklo.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/punpklo.s`
Positive MC test for `punpklo`; valid `.h <- .b` encodings are checked for low unpack, along with standard feature-gate and unknown-disassembly checks. It complements `punpkhi.s` by distinguishing only the opcode bit that selects low vs high unpack.
