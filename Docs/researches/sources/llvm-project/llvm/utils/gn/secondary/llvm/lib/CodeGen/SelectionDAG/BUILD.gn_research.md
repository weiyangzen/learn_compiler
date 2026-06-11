# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/CodeGen/SelectionDAG/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/CodeGen/SelectionDAG/BUILD.gn`
Purpose: builds `LLVMSelectionDAG`, the classic instruction-selection framework. Key symbols: legalization passes, DAG combiner, builder, printer/dumper, schedulers, fast isel support, and target lowering glue. Dependencies: `Analysis`, `CodeGen`, `IR`, `MC`, `Support`, `Target`, `TargetParser`, `Transforms/Utils`. Integration: major alternative/complement to GlobalISel for many backends. Risks/study: understand separation between `SelectionDAGBuilder`, legalization files, and target hooks in `TargetLowering.cpp`.
