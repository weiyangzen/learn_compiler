# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/LoongArch/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/LoongArch/BUILD.gn`
Purpose: defines `LLVMLoongArchCodeGen` and aggregate `group("LoongArch")`. Key symbols: TableGen for DAG isel, pseudo lowering, SD node info, plus dependency on parser-generated matcher due to noted review comment; sources cover lowering, atomic/pseudo expansion, merge-base-offset, opt-W instructions, and transforms. Dependencies: config, Analysis, CodeGen, AsmPrinter, SelectionDAG, IR, MC, Support, Target. Integration: comparatively lean backend. Risks/study: cross-dependency on asm matcher is a layering quirk worth noting.
