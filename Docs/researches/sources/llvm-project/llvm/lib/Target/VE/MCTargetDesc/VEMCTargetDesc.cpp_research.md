# Research: sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCTargetDesc.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCTargetDesc.cpp`
- Purpose: registers all VE MC-layer factories: asm info, instr info, reg info, subtarget info, code emitter, asm backend, streamers, and instruction printer.
- Important symbols/config: `createVEMCAsmInfo`, `createVEMCInstrInfo`, `createVEMCRegisterInfo`, `createVEMCSubtargetInfo`, streamer/printer creators, and `LLVMInitializeVETargetMC()`.
- Dependencies/integration: central MC bootstrap for the VE target; includes generated register/instruction/subtarget descriptions.
- Risks: default CPU falls back to `"generic"`; DWARF CFA init is hard-coded from `VE::SX11`; registration omissions would break assembler/disassembler flows.
- Study notes: this is the VE MC entry point analogous to target-machine init on the codegen side.
