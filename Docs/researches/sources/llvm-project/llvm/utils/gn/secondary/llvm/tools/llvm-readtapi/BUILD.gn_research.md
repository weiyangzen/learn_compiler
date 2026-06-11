# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-readtapi/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-readtapi/BUILD.gn`
Purpose: builds `llvm-readtapi` plus optional `readtapi` alias. Key symbols: TableGen `TapiOpts`, symlink group, executable with `DiffEngine.cpp` and main. Dependencies: BinaryFormat, Object, Option, Support, TextAPI, TextAPI/BinaryReader. Integration: text/binary TAPI inspection and diffing tool. Risks/study: no `driver_executable` wrapper here despite option generation.
