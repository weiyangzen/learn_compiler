# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/RISCVExegesisPasses.h

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/RISCVExegesisPasses.h`
- Purpose: declares custom RISC-V machine passes used by exegesis.
- Important symbols:
  - `createRISCVPreprocessingPass()`
  - `createRISCVPostprocessingPass()`
- Integration role: target hooks add these around standard RISCV CSR/VSETVLI expansion passes.
