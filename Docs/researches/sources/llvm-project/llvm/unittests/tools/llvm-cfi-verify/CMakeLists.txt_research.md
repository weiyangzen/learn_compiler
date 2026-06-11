# Research: sources/llvm-project/llvm/unittests/tools/llvm-cfi-verify/CMakeLists.txt

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-cfi-verify/CMakeLists.txt`
- Builds `CFIVerifyTests` from `FileAnalysis.cpp` and `GraphBuilder.cpp`, and links `LLVMCFIVerify`.
- `LLVM_LINK_COMPONENTS` pulls in broad MC/disassembly coverage (`AllTargets*`, `MC`, `Object`, `Symbolize`, `TargetParser`), which matches tests that initialize real target disassemblers.
- Integration role: unit-test harness for `llvm-cfi-verify` library code; risk is high link breadth and target-feature dependence, which can make tests build-configuration-sensitive.
