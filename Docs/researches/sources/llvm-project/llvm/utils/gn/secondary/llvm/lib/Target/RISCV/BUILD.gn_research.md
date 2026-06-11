# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/RISCV/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/RISCV/BUILD.gn`
Purpose: defines `LLVMRISCVCodeGen` and aggregate `group("RISCV")`. Key symbols: special `RISCVGenCompressInstEmitter`, macro fusion, DAG/global isel, multiple GISel combiners, pseudo lowering, register bank, SD node info; sources cover lowering, CSR/VSETVLI passes, compressed instruction transforms, vector optimizers, and target transforms. Dependencies: config, CodeGen, AsmPrinter, GlobalISel, SelectionDAG, IR, MC, Passes, Support, Target, TargetParser, IPO. Integration: backend combines classic, GISel, vector, and compressed-instruction machinery. Risks/study: compressed-emitter generation is explicitly unusual and included in multiple libraries with different defines.
