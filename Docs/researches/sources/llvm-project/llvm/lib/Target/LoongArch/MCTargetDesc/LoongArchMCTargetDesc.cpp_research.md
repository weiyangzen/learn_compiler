# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCTargetDesc.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCTargetDesc.cpp`
- Purpose: registers all LoongArch MC-layer components with LLVM’s `TargetRegistry`.
- Important symbols: creators for register info, instr info, subtarget info, asm info, inst printer, object/asm streamers; `LoongArchMCInstrAnalysis`; `LLVMInitializeLoongArchTargetMC`.
- Dependencies: generated `Gen*` includes, `LoongArchELFStreamer`, `LoongArchMCAsmInfo`, backend factory functions, target info singletons.
- Integration role: assembly/disassembly/object-emission bootstrap for both `loongarch32` and `loongarch64`.
- Risks/study notes: custom `MCInstrAnalysis` tracks only limited register state (`PCADDU18I`); branch/call/return inference for `JIRL` is semantically important for disassembly and CFG tools.
