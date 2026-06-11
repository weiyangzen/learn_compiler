# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxqv.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxqv.s`
Positive encoding/feature test for `fmaxqv` across `.8h/.4s/.2d`. It uses the standard SVE2p1/SME2p1 assembly-disassembly matrix.

Integration role: exact encoding contract for FP maximum reduction. Study note: these `*qv` tests are primarily about opcode tables and feature bits, not operand diversity.
