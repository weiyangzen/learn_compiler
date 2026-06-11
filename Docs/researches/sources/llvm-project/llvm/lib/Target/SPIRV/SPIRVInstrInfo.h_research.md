# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrInfo.h

Source group: `group-006582-13cb0b060a31`
Grouped report: `Docs/researches/groups/group-006582-13cb0b060a31_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrInfo.h`
- Purpose: declaration of SPIR-V `TargetInstrInfo` specialization and a small asm-printer comment flag enum.
- Important symbols:
  - `class SPIRVInstrInfo : public SPIRVGenInstrInfo`.
  - Exposes classifier APIs from the `.cpp`.
  - Overrides `analyzeBranch`, `removeBranch`, `insertBranch`, `copyPhysReg`.
  - Holds `const SPIRVRegisterInfo RI`.
  - `namespace SPIRV::AsmComments`: `ASM_PRINTER_WIDTH16`, `ASM_PRINTER_WIDTH64` flags used as `MachineInstr::AsmPrinterFlagTy`.
- Dependencies: `SPIRVRegisterInfo.h`, LLVM `TargetInstrInfo`, generated `SPIRVGenInstrInfo.inc`.
- Integration role: primary instruction-information interface consumed by the backend and generic LLVM passes.
- Risks: comment flag enum is tiny but ABI-sensitive for asm printing behavior; classifier additions require keeping header and implementation aligned.
- Study notes: treat this as the public contract for the behavior implemented in `SPIRVInstrInfo.cpp`.
