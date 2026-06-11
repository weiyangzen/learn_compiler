# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/PowerPC/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/PowerPC/BUILD.gn`
Purpose: defines `LLVMPowerPCCodeGen` and aggregate `group("PowerPC")`. Key symbols: TableGen for calling conv, DAG/fast/global isel, register bank, SD node info; sources cover GISel pieces plus PPC-specific passes for CTR loops, VSX, MASS entries, AIX ifunc prep, TLS, branch selector, and target transforms. Dependencies: config, Analysis, CodeGen, AsmPrinter, GlobalISel, SelectionDAG, IR, MC, Support, Target, TargetParser, Utils transforms. Integration: full PPC backend with both classic and GISel support. Risks/study: backend spans AIX/XCOFF and ELF concerns; MC and CodeGen boundaries matter.
