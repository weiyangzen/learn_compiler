# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Linker/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Linker/BUILD.gn`
Purpose: defines `LLVMLinker` for module linking. Key symbols: `IRMover.cpp`, `LinkModules.cpp`. Dependencies: `IR`, `Object`, `Support`, `TargetParser`, `Transforms/Utils`. Integration: used by `llvm-link`, LTO, IPO, and other whole-module workflows. Risks/study: IRMover is likely the core object to study for symbol/materialization/link rules.
