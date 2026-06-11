# Research: sources/llvm-project/llvm/unittests/TargetParser/CMakeLists.txt

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/TargetParser/CMakeLists.txt`
Purpose: builds `TargetParserTests`. Important configuration: minimal link components `Support` and `TargetParser`, then adds several parser/host/triple sources and links `LLVMTestingSupport` privately. Integration role: centralizes non-codegen target parsing and host-detection tests outside backend-specific suites. Study note: compared with target backend CMake files, this is intentionally lightweight and parser-focused.
