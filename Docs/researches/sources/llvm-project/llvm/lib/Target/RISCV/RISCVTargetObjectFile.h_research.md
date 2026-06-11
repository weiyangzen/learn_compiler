# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetObjectFile.h

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetObjectFile.h`
Purpose: declarations for RISC-V ELF and Mach-O object-file lowering helpers.

Important symbols/configuration: `RISCVELFTargetObjectFile` stores cached small-section pointers plus `SSThreshold` and declares overrides for initialization, section selection, module metadata extraction, constant/global small-section classification, text alignment, and GOTPCREL expression creation. `RISCVMachOTargetObjectFile` overrides `getNameWithPrefix`.

Dependencies: built on `TargetLoweringObjectFileImpl.h` and the generic MC/object-file lowering APIs.

Integration role: exposes the object-layout customization points implemented in the `.cpp` file to the rest of the backend via `RISCVTargetMachine::createTLOF`.

Risks: header-level risk is low; the main sensitivity is that section pointers and threshold state are mutable backend policy, so initialization order matters.

Study notes: this file is mainly an index of where RISC-V diverges from generic ELF/Mach-O lowering: small data, text alignment, GOTPCREL handling, and Mach-O symbol naming.
