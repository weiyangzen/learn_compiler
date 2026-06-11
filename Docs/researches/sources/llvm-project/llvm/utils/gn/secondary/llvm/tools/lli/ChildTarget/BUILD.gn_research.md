# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/lli/ChildTarget/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/lli/ChildTarget/BUILD.gn`
Purpose: builds `lli-child-target`, an auxiliary executor process. Key symbols: deps on Orc, Orc Shared, RuntimeDyld, Support; source `ChildTarget.cpp`. Integration: likely used by `lli`/Orc remote execution tests or modes. Risks/study: narrow host/executor boundary helper.
