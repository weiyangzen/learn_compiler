# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/incw-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incw-diagnostics.s`
Purpose: negative validation for `incw` scalar/vector forms. Important checks enforce `.s` vector width, legal scalar result registers, `mul` immediate range, predicate-pattern syntax, and no predicated MOVPRFX before vector forms. Integration role: word-element sibling of `inch`/`incd`. Risks/study notes: largely structural duplication, but still valuable for width-specific validation.
