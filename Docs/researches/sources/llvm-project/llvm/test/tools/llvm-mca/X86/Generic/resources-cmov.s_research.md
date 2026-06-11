# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-cmov.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-cmov.s`
Purpose: exhaustive conditional-move scheduler test across all 16 condition codes, 16/32/64-bit widths, and register vs memory sources. Important pattern: most reg forms are `2 uOps / 2 cyc / 0.67 RT`, while `cmova`/`cmovbe` families are slightly heavier (`3 uOps / 3 cyc / 1.00 RT`); memory forms add one load uOp and 5 cycles. Integration role: provides a large matrix ensuring llvm-mca canonicalizes all `cmovcc` spellings and keeps consistent width/condition modeling. Risks/study notes: this file is long and repetitive by design, so it is sensitive to any condition-code-specific scheduler tweak or disassembler normalization change.
