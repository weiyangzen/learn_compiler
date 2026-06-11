# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmad-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmad-diagnostics.s`
- Negative semantic test for predicated `fmad`.
- Covers invalid restricted predicates, width mismatches, and explicitly rejects indexed-element syntax on the last operand for this form.
- Integration role is ensuring the assembler distinguishes the plain four-register predicated form from indexed multiply-add families.
