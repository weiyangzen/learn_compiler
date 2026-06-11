# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86WinCOFFStreamer.cpp

Source group: `group-006613-8a1dfdfa3855`
Grouped report: `Docs/researches/groups/group-006613-8a1dfdfa3855_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86WinCOFFStreamer.cpp`
- Purpose: provides the X86 MC streamer implementation for WinCOFF object emission, including unwind/FPO handoff.
- Important symbols: `X86WinCOFFStreamer`, `emitInstruction` delegating to `X86_MC::emitInstruction`, `emitWinEHHandlerData`, `emitWindowsUnwindTables`, `emitCVFPOData`, `finishImpl`.
- Dependencies/config: depends on `MCWinCOFFStreamer`, `Win64EH::UnwindEmitter`, and `X86TargetStreamer`; unwind emission is tied to current `WinEH::FrameInfo`.
- Integration role: bridges generic MC streaming with X86 instruction encoding and Windows unwind metadata emission, especially section switching to `.xdata` and final unwind table flush.
- Risks/study notes: unwind info emission timing matters; `emitWinEHHandlerData` must emit immediately because the directive changes section. `emitCVFPOData` assumes target streamer is really an `X86TargetStreamer`.
