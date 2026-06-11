# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmsb-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmsb-diagnostics.s`
- Negative test for predicated `fmsb`.
- Rejects invalid restricted predicates, illegal element widths, and indexed last operands, confirming this form is plain four-register predicated arithmetic only.
- Integration role is keeping the fused multiply-subtract mnemonic distinct from indexed-lane MAC forms.
