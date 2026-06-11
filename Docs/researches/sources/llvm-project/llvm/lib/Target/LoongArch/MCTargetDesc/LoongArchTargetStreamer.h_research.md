# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchTargetStreamer.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchTargetStreamer.h`
- Purpose: declares generic and asm-specific LoongArch target streamers.
- Important symbols: stored `TargetABI`, getter/setter, directive virtuals, `LoongArchTargetAsmStreamer`.
- Dependencies: `LoongArch.h` for ABI enum, MC streamer classes.
- Integration role: common abstraction used by asm and ELF streamer implementations.
- Risks: default `TargetABI` is `ABI_Unknown`; callers must initialize it before querying.
