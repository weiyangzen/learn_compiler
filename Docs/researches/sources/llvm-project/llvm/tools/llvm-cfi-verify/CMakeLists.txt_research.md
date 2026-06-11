# Research: sources/llvm-project/llvm/tools/llvm-cfi-verify/CMakeLists.txt

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-cfi-verify/CMakeLists.txt`
Purpose: build recipe for the `llvm-cfi-verify` executable and its internal static library. Important configuration: links disassembly/object/symbolization components, adds `lib/`, and links the final tool against `LLVMCFIVerify`. Integration role: separates reusable CFI-analysis code from the CLI. Study note: tool behavior depends heavily on the library built under `lib/`.
