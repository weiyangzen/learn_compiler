# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/SystemZ/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/SystemZ/BUILD.gn`
Purpose: defines `LLVMSystemZCodeGen` and aggregate `group("SystemZ")`. Key symbols: TableGen for calling conv, DAG isel, SD node info; sources cover compare elimination, long branches, hazard recognition, machine scheduling, TDC, target transforms, and object file handling. Dependencies: config, Analysis, CodeGen, AsmPrinter, SelectionDAG, IR, MC, Support, Target, TargetParser, Scalar transforms. Integration: SystemZ backend. Risks/study: backend is compact but includes distinctive z/Architecture instruction-shortening/branching logic.
