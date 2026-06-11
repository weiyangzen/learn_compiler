# Research: sources/llvm-project/llvm/lib/Target/X86/X86FrameLowering.h

Source group: `group-006617-60e0f8310c19`
Grouped report: `Docs/researches/groups/group-006617-60e0f8310c19_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86FrameLowering.h`

Declares the X86-specific `TargetFrameLowering` subclass and exposes the API surface used by the X86 backend and generic frame-lowering pipeline.

Important symbols/configuration:
- Cached fields mirror subtarget invariants used across lowering: `STI`, `TII`, `TRI`, `SlotSize`, `Is64Bit`, `IsLP64`, `Uses64BitFramePtr`, `StackPtr`.
- Public overrides define the backend contract: prologue/epilogue emission, callee-save assignment/spill/restore, frame index resolution, call-frame pseudo elimination, segmented stack/HiPE hooks, shrink-wrapping checks, CFA/frame-base reporting, and pre-finalization hooks.
- Helper API shows the file’s internal decomposition: stack probing (`emitStackProbe*`), CFI emission (`BuildCFI`, `emitCalleeSavedFrameMoves*`), stack adjustment (`emitSPUpdate`, `BuildStackAdjustment`, `mergeSPUpdates`, `mergeSPAdd`, `BuildStackAlignAND`), WinEH helpers, FP/BP spill repair, and catchret materialization.

Dependencies and integration role:
- Depends on LLVM CodeGen core types (`MachineFunction`, `TargetFrameLowering`, `MachineInstrBuilder`, `MCCFIInstruction`) plus forward-declared X86 target components.
- Serves as the main interface between generic LLVM frame-lowering logic and X86-specific ABI/subtarget implementation in the `.cpp`.

Risks:
- The public/private split matters: several helpers are effectively part of backend-internal protocol, so signature changes ripple into multiple X86 lowering paths.
- Template `mergeSPUpdates` assumes callers understand nearby instruction/CFI layout; misuse would be easy.

Study notes:
- The header is a good map of responsibilities before reading the `.cpp`.
- Pay attention to which methods are `override` versus X86-only helpers; that separates generic pipeline entry points from local subroutines.
