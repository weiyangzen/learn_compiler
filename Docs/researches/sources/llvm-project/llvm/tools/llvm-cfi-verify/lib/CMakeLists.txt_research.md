# Research: sources/llvm-project/llvm/tools/llvm-cfi-verify/lib/CMakeLists.txt

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-cfi-verify/lib/CMakeLists.txt`
Purpose: build recipe for `LLVMCFIVerify`. Important configuration: links DWARF, MC, object, support, symbolization, and target parser components; compiles `FileAnalysis` and `GraphBuilder`. Integration role: packages the core binary-analysis logic for the frontend. Study note: `GraphBuilder` is referenced but not visible here, so `FileAnalysis` should be read as only one half of the analysis pipeline.
