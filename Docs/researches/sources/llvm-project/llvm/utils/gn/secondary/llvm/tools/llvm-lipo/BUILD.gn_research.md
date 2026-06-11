# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-lipo/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-lipo/BUILD.gn`
Purpose: builds `llvm-lipo` plus optional `lipo` alias. Key symbols: TableGen `LipoOpts`, symlink group, `driver_executable`. Dependencies: Object, Option, Support, TargetsToBuild, TargetParser. Integration: fat-binary manipulation tool. Risks/study: cctools aliasing is opt-in.
