# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ursqrte-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ursqrte-diagnostics.s`
Purpose: diagnostics for predicated reciprocal square-root estimate `ursqrte` as exercised here. It rejects non-`/m` predicates, out-of-range restricted predicates, and any width other than `.s`, similar to `urecpe-diagnostics.s`.
