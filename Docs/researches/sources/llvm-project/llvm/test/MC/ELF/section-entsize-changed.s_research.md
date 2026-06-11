# Research: sources/llvm-project/llvm/test/MC/ELF/section-entsize-changed.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/section-entsize-changed.s`
Negative test that reopening `.foo` with a different merge entry size errors, for both `.section` and `.pushsection`. It enforces section identity consistency across directives.
