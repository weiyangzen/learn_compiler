# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sclamp-diagnostics.s

Source group: `group-006719-6f8b15de8ebf`
Grouped report: `Docs/researches/groups/group-006719-6f8b15de8ebf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sclamp-diagnostics.s`
- Purpose: negative test for SME2 `sclamp`, focused on vector-list validation and suffix/element-width consistency.
- Important symbols/configuration: `not llvm-mc ... -mattr=+sme2` plus `FileCheck`; cases distinguish generic invalid operand failures from the more specific “first vector is a multiple of 2” vector-list diagnostic and “invalid element width”.
- Dependencies: parser/validator support for `sclamp` with 2-register vector lists and scalar vector operands of matching element type.
- Integration role: covers failure modes not visible in the positive file, especially malformed destination lists and mixed suffixes across operands.
- Risks/study notes: diagnostic specificity is inconsistent by case, implying some failures happen in generic operand matching before dedicated list validation; that can matter when changing matcher order.
