# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Sparc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Sparc/BUILD.gn`
Purpose: defines `LLVMSparcCodeGen` and aggregate `group("Sparc")`. Key symbols: TableGen for calling conv, DAG isel, and SD node info with namespace override `SPISD`; sources include delay-slot filler, Leon passes, lowering, frame/object file, transforms. Dependencies: config, CodeGen, AsmPrinter, SelectionDAG, IR, MC, Support, Target, TargetParser. Integration: modest CPU backend. Risks/study: SD node namespace customization is a notable detail.
