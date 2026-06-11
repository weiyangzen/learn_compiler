# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-jitlink/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-jitlink/BUILD.gn`
Purpose: builds `llvm-jitlink`. Key symbols: deps on BinaryFormat, ExecutionEngine/JITLink/Orc/RuntimeDyld, MC, Object, Support, TargetsToBuild, TargetParser; sources cover COFF/ELF/MachO/statistics/main drivers. Integration: command-line frontend to JITLink/Orc. Risks/study: non-mac/non-win builds export executable symbols for plugin/interop reasons.
