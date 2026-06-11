# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/Mips/CMakeLists.txt

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Mips/CMakeLists.txt`
- Purpose: build rules for the MIPS exegesis target library.
- Important configuration:
  - Adds LLVM MIPS source/binary target include dirs.
  - Builds static `LLVMExegesisMips` from `Target.cpp`.
  - Depends on `MipsCommonTableGen`.
- Integration role: target-specific registration layer.
