# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-dwp/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-dwp/BUILD.gn`
Purpose: builds `llvm-dwp` plus optional `dwp` alias. Key symbols: TableGen `Opts`, symlink group, `driver_executable`. Dependencies: DWP, DWARF, MC, Object, Option, Support, TargetsToBuild, TargetParser. Integration: `.dwp` packaging CLI. Risks/study: alias packaging is opt-in.
