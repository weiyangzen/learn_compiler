# Research: sources/llvm-project/llvm/test/MC/ELF/align.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/align.s`
Ensures switching to `.rodata` and aligning there does not retroactively increase `.text` alignment or size. The visible dependency is section switching plus per-section alignment tracking; this is a good study note for “alignment belongs to the current section only.”
