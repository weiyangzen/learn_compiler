# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430FrameLowering.h

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430FrameLowering.h`
Declares the frame-lowering hooks and helper methods such as `BuildCFI` and `emitCalleeSavedFrameMoves`. It is the contract consumed by subtarget/register-info code, and its exposed `STI`/`TII`/`TRI` references show how tightly frame lowering is coupled to the rest of the backend.
