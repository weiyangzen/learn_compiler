# Research: sources/llvm-project/llvm/tools/opt/CMakeLists.txt

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt/CMakeLists.txt`
Purpose: build definition for the `opt` tool and its reusable static driver library `LLVMOptDriver`.  
Important symbols/config: `LLVM_LINK_COMPONENTS`, `add_llvm_library(LLVMOptDriver STATIC ...)`, `add_llvm_tool(opt ...)`, `target_link_libraries(opt PRIVATE LLVMOptDriver)`, `setup_host_tool`.  
Integration/risk/study notes: the split keeps most driver logic in a library (`NewPMDriver.cpp`, `optdriver.cpp`) and a tiny executable TU (`opt.cpp`); link components reveal how broad `opt`’s dependency surface is.
