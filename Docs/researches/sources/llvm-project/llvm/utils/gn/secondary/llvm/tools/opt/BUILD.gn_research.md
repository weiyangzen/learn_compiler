# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/opt/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/opt/BUILD.gn`
Builds a reusable static library `LLVMOptDriver` from `NewPMDriver.cpp` and `optdriver.cpp`, then links `opt` against it. Non-mac/non-win adds `-rdynamic` for plugin support. Risk/study: plugin loading is the main build concern; driver/library split makes `:lib` the reusable integration seam.
