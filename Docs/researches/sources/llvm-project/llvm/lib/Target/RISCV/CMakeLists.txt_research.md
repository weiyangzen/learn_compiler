# Research: sources/llvm-project/llvm/lib/Target/RISCV/CMakeLists.txt

Source group: `group-006559-b66424a27b05`
Grouped report: `Docs/researches/groups/group-006559-b66424a27b05_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/CMakeLists.txt`
- Purpose: top-level build description for the LLVM RISC-V target backend.
- Important configuration:
  - Sets `LLVM_TARGET_DEFINITIONS RISCV.td`, then generates all major RISC-V TableGen artifacts: asm matcher/writer, compressor, DAG isel, disassembler tables, instruction/register/subtarget info, MC emitter, pseudo lowering, searchable tables, exegesis, SD node info.
  - Switches to `RISCVGISel.td` for GlobalISel-specific generated sources and combiner definitions.
  - Publishes `RISCVCommonTableGen`, which other subdirectories can depend on.
- Integration role:
  - Defines `RISCVCodeGen` as the main target library and enumerates the backend implementation files, including classic SelectionDAG, GlobalISel, scheduler/optimizer passes, target machine pieces, and ABI/object-file helpers.
  - Pulls in subdirectories for `AsmParser`, `Disassembler`, `MCTargetDesc`, `MCA`, and `TargetInfo`.
- Dependencies:
  - Links the backend against LLVM core/codegen subsystems plus `RISCVDesc`, `RISCVInfo`, and `TargetParser`.
- Risks/study notes:
  - This file is the build-time source of truth for generated `.inc` files used elsewhere in the subset, especially `RISCVGenAsmMatcher.inc` and `RISCVGenDisassemblerTables.inc`.
  - Changing TableGen definitions or generated target names here has wide fan-out into parser/disassembler/codegen compilation.
