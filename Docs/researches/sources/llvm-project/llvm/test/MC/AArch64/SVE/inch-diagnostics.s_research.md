# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/inch-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/inch-diagnostics.s`
Purpose: negative validation for `inch` scalar/vector forms. Important checks enforce vector width `.h`, reject scalar wrong registers, validate `mul` range and predicate-pattern syntax, and forbid predicated MOVPRFX before vector forms. Integration role: mirrors `incd` behavior for halfword elements. Risks/study notes: cross-comparing `inch/incw/incd` clarifies element-width-specific opcode and validation differences.
