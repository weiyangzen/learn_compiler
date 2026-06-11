# Research: sources/llvm-project/llvm/lib/Target/RISCV/Disassembler/CMakeLists.txt

Source group: `group-006559-b66424a27b05`
Grouped report: `Docs/researches/groups/group-006559-b66424a27b05_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/Disassembler/CMakeLists.txt`
- Purpose: builds the standalone RISC-V disassembler component library `LLVMRISCVDisassembler`.
- Important configuration:
  - Only source listed is `RISCVDisassembler.cpp`.
  - Links against `MC`, `MCDisassembler`, `RISCVDesc`, `RISCVInfo`, and `Support`.
  - Adds the library to the `RISCV` LLVM component grouping.
- Integration role:
  - Separates disassembly support from the main codegen target, matching LLVM’s MC-layer component layout.
- Risks/study notes:
  - Minimal file, but it defines the exact library boundary: disassembler code must stay within MC/disassembly dependencies and not rely on codegen-only pieces.
