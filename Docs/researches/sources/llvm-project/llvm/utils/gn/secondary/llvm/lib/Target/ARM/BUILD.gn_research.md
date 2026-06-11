# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/ARM/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/ARM/BUILD.gn`
Purpose: defines the ARM backend and aggregate `group("ARM")`. Key symbols: TableGen for calling conv, DAG/fast/global isel, pseudo lowering, register bank, SD node info; sources span ARM/Thumb lowering, schedulers, optimizations, MVE/MVE-tail predication, barriers, and target transforms. Dependencies: target-local sublibs, config, Analysis, CodeGen, AsmPrinter, GlobalISel, SelectionDAG, IR, MC, Support, Target, TargetParser, CFGuard/IPO/Utils transforms. Integration: full ARM codegen stack. Risks/study: ARM and Thumb variants share one backend target; source naming is the clearest guide to subdomain boundaries.
