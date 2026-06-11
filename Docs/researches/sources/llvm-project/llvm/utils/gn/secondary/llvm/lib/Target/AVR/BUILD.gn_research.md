# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AVR/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AVR/BUILD.gn`
Purpose: defines `LLVMAVRCodeGen` and aggregate `group("AVR")`. Key symbols: TableGen for calling conv, DAG isel, SD node info; sources cover printer, lowering, register/frame/subtarget/transform info, and shift expansion. Dependencies: local desc/info plus config, CodeGen, AsmPrinter, SelectionDAG, IR, MC, Support, Target. Integration: compact embedded-target backend. Risks/study: no separate utils/MCA/global isel layer; backend is comparatively small.
