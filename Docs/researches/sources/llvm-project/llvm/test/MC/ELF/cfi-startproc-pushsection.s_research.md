# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-startproc-pushsection.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-startproc-pushsection.s`
Verifies nested `.pushsection` / `.popsection` interactions with multiple simultaneous `.cfi_startproc` scopes, each tied to a different text section. This is mostly about section-stack correctness combined with unwind-frame bookkeeping.
