# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCTargetStreamer.h

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCTargetStreamer.h`
- Purpose: declares PPC-specific target-streamer extension points on top of `MCTargetStreamer`.
- Important symbols: virtual hooks `emitTCEntry`, `emitMachine`, `emitAbiVersion`, `emitLocalEntry`.
- Dependencies: `PPCMCAsmInfo.h` for `PPCMCExpr::Specifier`, MC streamer/expr types.
- Integration role: common interface implemented differently for asm, ELF, XCOFF, and Mach-O in `PPCMCTargetDesc.cpp`.
- Risks: default virtual methods are no-ops, so unsupported directives can silently disappear unless a concrete streamer overrides them.
- Study notes: the header is intentionally minimal; most semantics live in format-specific subclasses.
