# Research: sources/llvm-project/llvm/unittests/tools/llvm-mca/X86/CMakeLists.txt

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-mca/X86/CMakeLists.txt`
- Adds X86-specific includes, sources `TestIncrementalMCA.cpp` and `X86TestBase.cpp`, and links the `X86` component into `LLVMMCATests`.
- Depends on parent helper functions from `llvm-mca/CMakeLists.txt`.
- Integration role: X86-only extension point for MCA testing in this subset.
