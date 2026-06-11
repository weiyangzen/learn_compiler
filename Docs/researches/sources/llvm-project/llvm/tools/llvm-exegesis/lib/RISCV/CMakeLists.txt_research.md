# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/CMakeLists.txt

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/CMakeLists.txt`
- Purpose: build rules for the RISC-V exegesis target library.
- Important configuration:
  - Builds `RISCVExegesisPreprocessing.cpp`, `RISCVExegesisPostprocessing.cpp`, and `Target.cpp`.
  - Links `CodeGen`, `RISCV`, `Exegesis`, `MC`, etc.
- Integration role: packages RISC-V target support plus custom machine passes.
