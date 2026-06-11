# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCELFStreamer.h

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCELFStreamer.h`
- Purpose: declares the custom ELF streamer and the GOT-to-PCREL pair helper.
- Important symbols: `PPCELFStreamer`, `isPartOfGOTToPCRelPair`, and `createPPCELFStreamer`.
- Integration: exposes the PowerPC-specific ELF streamer to target initialization code.
- Study notes: the header comments explain the `LastLabel` mechanism, which is central to keeping same-line labels attached to the real aligned instruction fragment rather than an inserted nop.
