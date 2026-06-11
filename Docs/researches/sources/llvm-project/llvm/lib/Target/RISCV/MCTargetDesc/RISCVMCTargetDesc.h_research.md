# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCTargetDesc.h

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCTargetDesc.h`
Public MC-target descriptor header declaring factory functions (`createRISCVMCCodeEmitter`, `createRISCVAsmBackend`, object writers) and exporting generated register/instruction/subtarget enums via `RISCVGen*.inc`. It also exposes `RISCV::updateCZceFeatureImplications`. Integration role is the umbrella include that most RISC-V MC files pull in to get enum IDs and constructors. Risk is mostly generated-header coupling and ABI surface breadth.
