# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-nm/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-nm/BUILD.gn`
Purpose: builds `llvm-nm` plus optional `nm` alias. Key symbols: TableGen `Opts`, symlink group, driver executable. Dependencies: Bitcode Reader, Demangle, IR, Object, Option, Support, all-target asm parsers/descs/infos, TargetParser. Integration: symbol-dumping tool that also understands IR object content. Risks/study: does not depend on all-target disassemblers, only registration/info.
