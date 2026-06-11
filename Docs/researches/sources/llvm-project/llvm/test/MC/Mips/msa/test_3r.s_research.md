# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_3r.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_3r.s`
- Purpose/coverage: very large positive encoding suite for 3-register integer/vector MSA ops, including arithmetic, comparisons, packing/unpacking, shifts, averages, dot products, reductions, and shuffle-like forms.
- Notes: This is a core encoding oracle for MSA ALU behavior. Its size makes it especially useful when auditing opcode-field layouts across element widths because many mnemonic families appear side by side.
