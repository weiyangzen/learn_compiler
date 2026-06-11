# Research: sources/llvm-project/llvm/test/tools/llvm-profgen/Inputs/split-dwarf-split.dwo.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-profgen/Inputs/split-dwarf-split.dwo.yaml`
Companion DWO-only ELF fixture for true split DWARF mode. It contains only `.dwo` string, abbrev, info, and string-offset sections plus the original build recipe in comments. Study note: paired with the previous file, it isolates consumer behavior when debug info lives entirely in the `.dwo`.
