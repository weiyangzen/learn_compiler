# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmax-diagnostics.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmax-diagnostics.s`
Purpose: negative tests for SME2 `fmax` operand checking.

Important symbols/configuration: cases validate list shape/alignment, restricted scalar register range `z0.h..z15.h`, and suffix/type mismatches. Error coverage includes both generic invalid operand failures and specific vector-list diagnostics.

Dependencies: `llvm-mc`, `FileCheck`, SME2.

Integration role: constrains parser/matcher behavior for mixed list-plus-scalar and list-plus-list `fmax` forms.

Risks/study notes: the invalid suffix case still reports the restricted-register message, indicating matcher precedence matters and that suffix errors may surface through register-class restriction rather than element-type wording.
