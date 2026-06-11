# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxnmqv-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxnmqv-diagnostics.s`
Negative test for `fmaxnmqv`, covering restricted predicates, destination register class, and FP element-width matching.

Integration role: parser validation for FP reduction max-number. Study note: same grammar as `faddqv`, different opcode semantics.
