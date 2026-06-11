# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lsrr-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsrr-diagnostics.s`
Purpose: negative checks for `lsrr`, validating restricted predicate range and element-width matching only. Dependencies are just `llvm-mc` diagnostics with `+sve`. Study note: like `lslr-diagnostics.s`, it documents the minimal semantic checks for this register-register predicated shift family.
