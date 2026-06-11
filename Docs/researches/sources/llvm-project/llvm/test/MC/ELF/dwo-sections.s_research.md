# Research: sources/llvm-project/llvm/test/MC/ELF/dwo-sections.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/dwo-sections.s`
Positive split-DWARF test: normal object keeps `.text`, while the sidecar DWO file holds `.foo.dwo` with resolved data. It shows how `-split-dwarf-file` partitions emitted sections.
