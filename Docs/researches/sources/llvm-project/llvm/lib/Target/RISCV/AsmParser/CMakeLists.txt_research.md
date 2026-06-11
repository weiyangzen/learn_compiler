# Research: sources/llvm-project/llvm/lib/Target/RISCV/AsmParser/CMakeLists.txt

Source group: `group-006558-33c65b9a3548`
Grouped report: `Docs/researches/groups/group-006558-33c65b9a3548_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/AsmParser/CMakeLists.txt`
CMake fragment defining the `LLVMRISCVAsmParser` component library.

Important symbols/configuration:
- `add_llvm_component_library(LLVMRISCVAsmParser ...)`
- Source list contains `RISCVAsmParser.cpp`.
- Links against `MC`, `MCParser`, `RISCVDesc`, `RISCVInfo`, `Support`, `TargetParser`.
- Added to LLVM component `RISCV`.

Dependencies:
- Build-time dependency set indicates this library sits on top of generic MC parsing plus RISCV-specific descriptor/info libraries.

Integration role:
- Wires up the RISCV assembler parser as a distinct LLVM component library within the RISCV backend.

Risks:
- Build-only metadata; risks are dependency omissions or component misregistration rather than runtime logic issues.

Study notes:
- Compared with the tiny PowerPC target-info CMake entry, this parser component depends on a fuller MC/parser stack, reflecting its place deeper in the frontend-to-MC pipeline.
