# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaFrameLowering.cpp

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaFrameLowering.cpp`
- Purpose: implements prologue/epilogue generation, call-frame pseudo elimination, callee-save handling, and scavenging-slot setup.
- Important symbols: `emitPrologue`, `emitEpilogue`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`, `determineCalleeSaves`, `processFunctionBeforeFrameFinalized`. Constants: `UNITS_PER_WORD`, `MIN_FRAME_SIZE`.
- Dependencies: `XtensaInstrInfo`, `XtensaRegisterInfo`, `XtensaMachineFunctionInfo`, `XtensaSubtarget`, LLVM CFI machinery.
- Integration role: realizes ABI differences between call0 and windowed ABIs. Windowed mode uses `ENTRY`, `MOVSP`, optional extra alignment fixup, and sometimes saves the frame register in `A8`.
- Risks: stack size/object offsets are rewritten after prologue decisions, so any consumer assuming original offsets will break; windowed large-frame path hardcodes `A8` temp usage; code asserts shrink-wrapping is unsupported; alignment logic depends on over-allocation by `MaxAlignment`.
- Study notes: read together with `XtensaRegisterInfo::getFrameRegister` and `XtensaISelLowering::LowerDYNAMIC_STACKALLOC`; varargs/frame-address behavior depends on whether FP is forced.
