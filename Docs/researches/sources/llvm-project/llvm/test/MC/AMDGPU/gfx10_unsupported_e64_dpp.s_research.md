# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_e64_dpp.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_e64_dpp.s`
Large negative coverage matrix for gfx10 VOP3/VOP3P-style instructions with explicit `_e64_dpp` suffixes, spanning arithmetic, comparisons, conversions, transcendental ops, and pack/unpack forms. Important details are mixed operand kinds, DPP controls, literal/immediate use, clamp/abs/neg/op_sel-like syntactic pressure, and the canonical error `e64_dpp variant of this instruction is not supported`; this is an assembler capability boundary test, but its breadth makes it sensitive to any selective support expansion.
