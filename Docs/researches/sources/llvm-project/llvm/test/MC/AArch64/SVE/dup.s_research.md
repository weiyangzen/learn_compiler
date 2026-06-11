# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/dup.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dup.s`
Positive test showing `dup` disassembles canonically as `mov` for scalar-register, immediate, and lane-broadcast forms, including reinterpretation of out-of-range negative immediates into in-range element values. It is a key alias/normalization regression file for SVE broadcast semantics.
