# Research: sources/llvm-project/llvm/lib/Transforms/IPO/CMakeLists.txt

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/CMakeLists.txt`
- Purpose: builds the `LLVMipo` component library and declares which IPO transform sources belong to it.
- Important symbols/configuration: `add_llvm_component_library(LLVMipo ...)`, `COMPONENT_NAME IPO`, `ADDITIONAL_HEADER_DIRS`, `DEPENDS intrinsics_gen omp_gen`, and `LINK_COMPONENTS` list.
- Dependencies/integration: this is the build-time aggregation point for IPO passes such as `BarrierNoopPass.cpp`, `BlockExtractor.cpp`, `FunctionAttrs.cpp`, etc. Linked LLVM subsystems include analysis, IR IO, transform utils, instrumentation, OpenMP frontend, and more.
- Risks/study notes: duplicate `Demangle` appears in `LINK_COMPONENTS`; source membership here is the authoritative subset boundary for the IPO library in this prompt.
