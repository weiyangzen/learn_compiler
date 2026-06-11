# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsTargetStreamer.h

Source group: `group-006530-02da008801b9`
Grouped report: `Docs/researches/groups/group-006530-02da008801b9_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsTargetStreamer.h`
- Purpose: declares the MIPS target-streamer API and the two concrete backends used here: assembly-text and ELF-object streamers.
- Important symbols/configuration: virtual directive hooks for `.set`, `.module`, PIC helpers, frame/mask directives, and GP/TP/DTP-relative data; helper instruction builders (`emitR`, `emitRRR`, `emitStoreWithImmOffset`, etc.); ABI state via `std::optional<MipsABIInfo> ABI` and `MipsABIFlagsSection ABIFlagsSection`.
- Dependencies: inherits from `MCTargetStreamer`; relies on LLVM MC types (`MCStreamer`, `MCELFStreamer`, `MCRegister`, `MCExpr`, `MCSubtargetInfo`) and MIPS ABI metadata headers.
- Integration role: this is the interface between the MIPS assembler/parser/printer layer and actual emission backends; callers can drive directives uniformly while format-specific subclasses decide whether to print syntax, emit fixups, or mutate ELF metadata.
- Risks/study notes: `getABI()` asserts if `ABI` was never initialized; `setPic()` is a no-op except in ELF streamer; `ModuleDirectiveAllowed` is mutable global state on the streamer instance; many semantics depend on subclass override presence rather than the base declaration alone.
