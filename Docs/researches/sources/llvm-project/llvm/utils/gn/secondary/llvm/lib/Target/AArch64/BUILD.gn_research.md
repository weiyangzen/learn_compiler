# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AArch64/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AArch64/BUILD.gn`
Purpose: defines the full AArch64 backend and aggregate `group("AArch64")`. Key symbols: extensive TableGen steps for calling conv, DAG isel, fast isel, multiple GlobalISel combiners/lowering, pseudo lowering, register bank, and SD node info; `LLVMAArch64CodeGen` sources cover backend passes, lowering, schedulers, SME/SVE/pointer-auth/stack-tagging, and GISel pieces. Dependencies: target-local sublibs plus Analysis, CodeGen, AsmPrinter, GlobalISel, SelectionDAG, Passes, Target, TargetParser, and several transforms. Integration: `group("AArch64")` intentionally represents the whole directory tree for forwarding-target compatibility. Risks/study: special group semantics differ from most directories; numerous generated combiners mean TableGen artifacts are central.
