# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvt-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvt-diagnostics.s`
- Negative test for `fcvt` element-width and predicate restrictions.
- Key rejected forms are same-width conversions (`z0.h <- z0.h`, etc.) and use of restricted predicates outside `p0..p7`.
- Serves as parser/semantic guardrail for vector FP-width conversion rules. Risk is mostly diagnostic-string churn.
