# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCTargetDesc.cpp

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCTargetDesc.cpp`
- Central MC target-registration file for MIPS.
- Initializes generated MC instruction/register/subtarget descriptors, CodeView register mappings, default CPU selection (`selectMipsCPU()`), MC asm info, subtarget info, inst printer, code emitter, asm backend, ELF/COFF streamers, target streamers, and instruction analysis.
- `MipsMCInstrAnalysis::evaluateBranch()` classifies final operands by operand type to compute absolute or PC-relative branch targets for tools.
- `LLVMInitializeMipsTargetMC()` registers all MC-layer factories for four targets: `mips`, `mipsel`, `mips64`, `mips64el`.
- Integration role: this is the assembly/disassembly/object-emission bootstrap for the target.
- Risks: factory registration must stay consistent across endian/word-size variants; a missing registration disables a whole MC feature path at runtime.
- Study note: if a MIPS MC feature is “not found,” this file is the first place to verify registration.
