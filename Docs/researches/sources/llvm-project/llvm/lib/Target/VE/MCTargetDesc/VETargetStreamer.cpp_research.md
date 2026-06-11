# Research: sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VETargetStreamer.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VETargetStreamer.cpp`
- Purpose: implements VE target-streamer classes for textual `.register` directives and ELF streamer specialization.
- Important symbols/config: `VETargetStreamer`, `VETargetAsmStreamer::{emitVERegisterIgnore,emitVERegisterScratch}`, `VETargetELFStreamer::getStreamer`.
- Dependencies/integration: textual streamer uses `VEInstPrinter::getRegisterName` and lowercases register names.
- Risks: ELF streamer methods are currently no-ops for the register directives, so only asm output reflects them.
- Study notes: small but useful for target-specific assembly directives outside ordinary instructions.
