# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaRegisterInfo.cpp

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaRegisterInfo.cpp`
- Implements callee-saved/preserved masks, reserved regs, frame-index elimination, and frame-register selection.
- Important symbols: `getCalleeSavedRegs`, `getCallPreservedMask`, `getReservedRegs`, `eliminateFrameIndex`, `getFrameRegister`.
- Dependencies: generated register info, `XtensaInstrInfo`, `XtensaSubtarget`, machine frame info.
- Integration role: translates abstract frame indices into concrete `[frame/base reg + imm]` forms and selects ABI-specific FP registers (`A15` non-windowed, `A7` windowed).
- Risks:
  - Frame-index elimination always computes `Offset = SPOffset + StackSize + imm`, then may synthesize an address computation if it does not fit the opcode.
  - Choice of `SP` vs frame register for object classes is heuristic over callee-saved FI range; bugs here would misaddress locals/args.
  - Comment typo for `THREADPTR` says “Reserve frame pointer”.
- Study notes: read with `emitPrologue`/`emitEpilogue`; the frame register chosen here explains why windowed ABI prologue saves/restores FP-related state specially.
