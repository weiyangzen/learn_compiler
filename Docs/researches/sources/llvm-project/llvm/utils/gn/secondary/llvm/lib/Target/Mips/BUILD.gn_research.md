# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Mips/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Mips/BUILD.gn`
Purpose: defines `LLVMMipsCodeGen` and aggregate `group("Mips")`. Key symbols: TableGen for calling conv, DAG/fast/global isel, pseudo lowering, post-legalize combiner, register bank, SD node info; sources span Mips16/SE variants, fast isel, delay slots, combiners, module isel, PIC/call optimizations, and target transforms. Dependencies: config, Analysis, CodeGen, AsmPrinter, GlobalISel, SelectionDAG, IR, MC, Support, Target, TargetParser. Integration: multi-subtarget backend with both legacy and GlobalISel pieces. Risks/study: Mips16 vs SE split is prominent; codebase partitioning matters.
