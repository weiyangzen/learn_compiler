# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86WinCOFFTargetStreamer.cpp

Source group: `group-006613-8a1dfdfa3855`
Grouped report: `Docs/researches/groups/group-006613-8a1dfdfa3855_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86WinCOFFTargetStreamer.cpp`
- Purpose: implements X86-only COFF directives for both textual asm output and object-side CodeView FPO metadata generation.
- Important symbols: `X86WinCOFFAsmTargetStreamer` prints `.code*` and `.cv_fpo_*`; `X86WinCOFFTargetStreamer` stores `FPOData`; `FPOInstruction`, `FPOStateMachine`, `emitFrameDataRecord`, `emitFPOData` synthesize CodeView `FrameData` subsections.
- Dependencies/config: uses `MCCodeView`, `CodeViewContext`, `MCRegisterInfo`, `DenseMap`, temp labels, and X86 register enums; object streamer only activates on COFF in `createX86ObjectTargetStreamer`.
- Integration role: this is the concrete implementation behind `X86TargetStreamer` FPO hooks called from `X86AsmPrinter`/WinCOFF streamer paths, enabling debugger-consumable FPO records for x86 Windows.
- Risks/study notes: correctness depends on directive ordering and the local state machine. Prologue validation is strict, stack alignment requires a frame register, and emitted frame strings encode debugger CFA logic in a non-obvious mini-language.
