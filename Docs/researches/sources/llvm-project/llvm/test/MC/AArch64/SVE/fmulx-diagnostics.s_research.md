# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmulx-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmulx-diagnostics.s`
Purpose: negative parser/validator coverage for `fmulx`. Important checks enforce tied destination/source operands, legal element widths, and restricted predicates `p0..p7`. Dependencies: `llvm-mc` error emission matched with `FileCheck`. Integration role: pins operand-validation diagnostics separately from encoding tests. Risks/study notes: diagnostic wording is part of the contract here; small parser-message edits require synchronized updates.
