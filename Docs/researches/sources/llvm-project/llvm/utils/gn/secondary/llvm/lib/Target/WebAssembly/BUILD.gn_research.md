# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/WebAssembly/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/WebAssembly/BUILD.gn`
Purpose: defines `LLVMWebAssemblyCodeGen` and aggregate `group("WebAssembly")`. Key symbols: TableGen for DAG/fast/global isel, post/pre-legalize combiners, register bank, SD node info; sources cover CFG stackification/sorting, exception/debug fixups, explicit locals, EH lowering, reference types, register stackify/coloring, and many WebAssembly-specific passes. Dependencies: config, Analysis, CodeGen, AsmPrinter, GlobalISel, SelectionDAG, IR, MC, Support, Target, TargetParser. Integration: full wasm backend with unusual structured-control-flow transforms. Risks/study: control-flow restructuring passes are a key backend difference from native targets.
