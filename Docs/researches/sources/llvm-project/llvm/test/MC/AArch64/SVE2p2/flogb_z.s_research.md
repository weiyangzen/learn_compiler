# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/flogb_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/flogb_z.s`
Positive encoding regression for unary predicated `flogb` on `.h/.s/.d`. RUN lines cover both `+sve2p2` and `+sme2p2`; study note: this file is representative of the many unary FP ops whose encodings differ mostly by opcode subfield, not operand structure.
