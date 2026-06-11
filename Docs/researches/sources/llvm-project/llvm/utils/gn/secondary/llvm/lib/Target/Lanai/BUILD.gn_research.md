# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Lanai/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Lanai/BUILD.gn`
Purpose: defines `LLVMLanaiCodeGen` and aggregate `group("Lanai")`. Key symbols: TableGen for calling conv, DAG isel, SD node info; sources cover printer, delay-slot filler, lowering, mem-ALU combiner, machine function info, target object file. Dependencies: config, Analysis, CodeGen, AsmPrinter, SelectionDAG, IR, MC, Support, Target, TargetParser. Integration: compact backend with delay-slot handling. Risks/study: one of the smaller backends; easier to study end-to-end.
