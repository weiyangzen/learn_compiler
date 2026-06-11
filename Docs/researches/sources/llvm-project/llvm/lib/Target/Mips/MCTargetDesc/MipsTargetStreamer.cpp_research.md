# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsTargetStreamer.cpp

Source group: `group-006530-02da008801b9`
Grouped report: `Docs/researches/groups/group-006530-02da008801b9_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsTargetStreamer.cpp`
- Purpose: implements MIPS target-streamer behavior for three output modes: base no-op/default logic (`MipsTargetStreamer`), textual assembly emission (`MipsTargetAsmStreamer`), and ELF object emission (`MipsTargetELFStreamer`).
- Important symbols/configuration: `RoundSectionSizes` hidden CLI option; `GPReg` state for PIC/context-pointer directives; `ModuleDirectiveAllowed` gate; `ABI`/`ABIFlagsSection`; saved procedure metadata (`GPRInfoSet`, `FPRInfoSet`, `FrameInfoSet`); feature helpers `isMicroMips()` and `isMips32r6()`.
- Core logic: helper emitters (`emitR*`, `emitAddu`, `emitDSLL`, `emitNop`, delay-slot emission) centralize MCInst construction; large-offset load/store helpers synthesize `lui` + `addu` + final memory op; `.cplocal/.cpload/.cprestore/.cpsetup/.cpreturn` expand differently by ABI/PIC mode; ELF streamer sets/updates MIPS ELF `e_flags`, emits `.pdr`, `.MIPS.abiflags`, option records, and reloc/fixup payloads for GP/TP/DTP-relative values.
- Dependencies/integration: tightly coupled to LLVM MC layer (`MCStreamer`, `MCAssembler`, `MCELFStreamer`, `MCSymbolELF`, `MCSpecifierExpr`), MIPS ABI/feature metadata (`MipsABIInfo`, `MipsABIFlagsSection`, `MipsBaseInfo`), and `MipsELFStreamer` for deferred reloc/option record work.
- Risks/study notes: constructor/destructor split for ELF flags is explicitly called a hack and depends on later ABI initialization; many base virtuals are intentional no-ops, so behavior lives only in derived streamers; `.module` validity is stateful and easy to break via `forbidModuleDirective()`; PIC expansion differs sharply across O32 vs N32/N64; section-size rounding is verification-oriented and changes object layout.
