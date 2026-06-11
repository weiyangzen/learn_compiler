# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/incd-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incd-diagnostics.s`
Purpose: negative coverage for `incd` scalar and vector forms. Important checks reject wrong register classes, wrong vector element width unless `z?.d`, invalid `mul` immediates, invalid predicate patterns, and predicated MOVPRFX before vector form. Integration role: validates both scalar and vector-length increment semantics for doubleword elements. Risks/study notes: this file is richer than `incb-diagnostics.s` because `incd` has vector forms and MOVPRFX rules.
