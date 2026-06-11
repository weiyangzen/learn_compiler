# Research: sources/llvm-project/llvm/lib/Target/RISCV/TargetInfo/CMakeLists.txt

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/TargetInfo/CMakeLists.txt`
- Purpose: builds the `LLVMRISCVInfo` component library from `RISCVTargetInfo.cpp`.
- Key configuration: links `MC` and `Support`; adds the library to the `RISCV` component.
- Dependencies/integration: this is the target-info layer, separate from codegen and MC desc.
- Risks/study notes: minimal build glue; useful for locating where RISC-V target registration begins in the build graph.
