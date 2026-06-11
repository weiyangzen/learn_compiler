# Research: sources/llvm-project/llvm/tools/llvm-as/CMakeLists.txt

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-as/CMakeLists.txt`
Purpose: build recipe for the standalone LLVM assembler. Important configuration: links parser/bitwriter/core/support, depends on `intrinsics_gen`, and calls `setup_host_tool` to expose a host-built tool variant. Integration role: standard CLI tool build plus host-tool plumbing needed elsewhere in the LLVM build. Study note: host-tool setup matters for bootstrap/cross builds more than runtime behavior.
