# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kFrameLowering.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kFrameLowering.cpp`
- Purpose: implements prologue/epilogue emission, call-frame pseudo elimination, stack reference calculation, and callee-save spill/restore for M68k.
- Important symbols: `hasFPImpl`, `hasReservedCallFrame`, `getFrameIndexReference`, `emitPrologue`, `emitEpilogue`, `emitSPUpdate`, `mergeSPUpdates`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`.
- Dependencies: `M68kInstrInfo`, `M68kRegisterInfo`, `M68kMachineFunctionInfo`, DWARF CFI builders, stack alignment helpers.
- Integration role: central ABI/frame-layout implementation affecting generated code, unwind info, tail calls, dynamic allocas, and base/frame pointer usage.
- Risks/study notes: this is one of the most stateful files in the subset. Tail-call return-area handling, stack realignment, and combined `MOVEM` callee-save logic are subtle and cross-cut many passes.
