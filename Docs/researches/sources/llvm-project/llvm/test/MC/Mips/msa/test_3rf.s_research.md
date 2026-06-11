# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_3rf.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_3rf.s`
- Purpose/coverage: large positive encoding suite for 3-register floating/vector MSA instructions, including arithmetic/comparisons (`fadd`, `fsub`, `fceq`, `fcle`, `fcult`, etc.), exponent/fused ops, and Q-format arithmetic (`madd_q`, `mul_q`, `maddr_q`, `msubr_q`).
- Notes: This is the floating-point counterpart to `test_3r.s`. Integration role is encoder coverage for MSA FP opcode space, which is easy to confuse with scalar COP1 encodings.
