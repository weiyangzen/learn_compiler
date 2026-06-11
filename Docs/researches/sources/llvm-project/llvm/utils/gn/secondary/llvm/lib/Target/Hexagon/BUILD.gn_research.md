# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Hexagon/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Hexagon/BUILD.gn`
Purpose: defines `LLVMHexagonCodeGen` and aggregate `group("Hexagon")`. Key symbols: TableGen for calling conv, DAG isel, DFA packetizer, SD node info; sources emphasize VLIW packetization, hardware loops, schedulers, vector/HVX handling, RDF optimizations, and many Hexagon-specific transforms. Dependencies: config, Analysis, CodeGen, AsmPrinter, SelectionDAG, IR, MC, Passes, Support, Target, TargetParser, Utils transforms. Integration: notable backend for VLIW-style scheduling/MCA-related study. Risks/study: packetization and HVX paths are likely the main complexity centers.
