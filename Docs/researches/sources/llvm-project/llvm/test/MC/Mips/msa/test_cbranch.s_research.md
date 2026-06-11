# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_cbranch.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_cbranch.s`
- Purpose/coverage: positive encoding and fixup test for MSA conditional branches `bnz.*`, `bz.*`, `bnz.v`, and `bz.v`, using both immediate targets and symbolic targets.
- Notes: Important integration detail is automatic delay-slot `nop` emission in the printed output. The symbolic cases also check `fixup_Mips_PC16`, so this file spans parser, encoder, branch semantics, and relocation generation.
