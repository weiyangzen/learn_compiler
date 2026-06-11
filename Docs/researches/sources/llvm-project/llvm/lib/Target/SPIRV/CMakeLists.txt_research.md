# Research: sources/llvm-project/llvm/lib/Target/SPIRV/CMakeLists.txt

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/CMakeLists.txt`
- Purpose: top-level build script for the SPIR-V backend, its TableGen products, component grouping, and subdirectories.
- Key configuration: emits asm writer, GlobalISel, instr/reg/subtarget/tables, and pre-legalizer combiner includes; builds `SPIRVCodeGen` from a large source set and links core LLVM codegen libraries plus `SPIRVAnalysis`, `SPIRVDesc`, `SPIRVInfo`.
- Dependencies/integration: establishes the full backend composition and adds `MCTargetDesc`, `TargetInfo`, and `Analysis` subdirs.
- Risks/study notes: this file is the best high-level map of backend subsystems and generated artifacts.
