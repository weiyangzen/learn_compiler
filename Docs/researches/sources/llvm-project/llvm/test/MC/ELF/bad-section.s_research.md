# Research: sources/llvm-project/llvm/test/MC/ELF/bad-section.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/bad-section.s`
Confirms `.section "foo"-bar` is not accepted, matching GNU as behavior. This protects the section-directive grammar from accidentally treating expressions after quoted names as legal.
