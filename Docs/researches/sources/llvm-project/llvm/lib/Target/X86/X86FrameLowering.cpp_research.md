# Research: sources/llvm-project/llvm/lib/Target/X86/X86FrameLowering.cpp

Source group: `group-006617-60e0f8310c19`
Grouped report: `Docs/researches/groups/group-006617-60e0f8310c19_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86FrameLowering.cpp`

Implements most of X86 frame lowering for LLVM `MachineFunction`s: prologue/epilogue emission, stack-pointer adjustment, callee-save layout, DWARF/Windows unwind metadata, stack probing, segmented-stack/HiPE special prologues, and frame/base-pointer recovery logic.

Important symbols and logic:
- `X86FrameLowering::X86FrameLowering` caches subtarget-derived invariants: `SlotSize`, `Is64Bit`, `IsLP64`, `Uses64BitFramePtr`, `StackPtr`.
- Frame-shape predicates drive later lowering: `hasReservedCallFrame`, `canSimplifyCallFramePseudos`, `needsFrameIndexResolution`, `hasFPImpl`, `has128ByteRedZone`, `isWin64Prologue`, `needsDwarfCFI`.
- Stack adjust helpers are central: `emitSPUpdate`, `BuildStackAdjustment`, `mergeSPUpdates`, `mergeSPAdd`, `BuildStackAlignAND`. They choose `LEA` vs `ADD/SUB`, split huge adjustments, optionally use `push/pop`, and preserve `EFLAGS` constraints.
- Stack probing is split between helper-call and inline forms: `emitStackProbe`, `emitStackProbeCall`, `emitStackProbeInline*`, including a special CFG-expanding CoreCLR Win64 path and generic block/loop probing paths.
- `emitPrologue` and `emitEpilogue` are the main integration points. They coordinate red-zone elision, Win64 SEH restrictions, DWARF CFI, stack realignment, Swift async frame tagging, interrupt handlers, funclets, tail-call reserve areas, callee-save pushes/pops, and AMX `TILERELEASE`.
- Callee-save handling is distributed across `assignCalleeSavedSpillSlots`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`, with push2/pop2 support and WinEH XMM slot bookkeeping.
- Addressing and unwind helpers: `getFrameIndexReference*`, `getWin64EHFrameIndexRef`, `getPSPSlotOffsetFromSP`, `getWinEHFuncletFrameSize`, `getWinEHParentFrameOffset`, `BuildCFI`, `emitCalleeSavedFrameMoves*`.
- Late repair paths handle exceptional cases: `spillFPBP*` saves/restores FP/BP around inline asm or calls that clobber them; `restoreWin32EHStackPointers*` repairs Win32 EH parent/funclet state.

Dependencies and integration role:
- Deeply tied to `X86Subtarget`, `X86InstrInfo`, `X86RegisterInfo`, `X86MachineFunctionInfo`, `MachineFrameInfo`, `MachineBasicBlock`, `MachineRegisterInfo`, `WinEHFuncInfo`, and MC CFI/unwind instruction builders.
- This is backend glue between target ABI/subtarget policy and the generic CodeGen pipeline. Many later passes assume its stack layout and CFI side effects are correct.

Risks:
- Extremely stateful and ABI-sensitive. Small changes can silently break unwind info, Win64 legal epilogues, funclets, or stack probing.
- Many branches depend on subtle liveness/flag conditions (`EFLAGS`, live-ins, reserved-call-frame state, x32 vs LP64, Win32 vs Win64).
- CFG-mutating probe/segmented-stack/HiPE paths create and splice `MachineBasicBlock`s; correctness depends on successor/live-in recomputation.
- Comments indicate known limitations: shrink-wrapping restrictions, some unsupported large-code-model thunk combinations, and assumptions about nearby CFI placement in `mergeSPUpdates`.

Study notes:
- Read in this order: stack-adjust helpers, `emitPrologue`, `emitEpilogue`, frame-index reference helpers, then special cases (WinEH, probes, segmented stack, FP/BP spill repair).
- Track three “base” notions separately: architectural SP, FP, and optional base pointer; much of the file is choosing which one is authoritative for a given object or ABI state.
- Watch for x32: `Is64Bit` can be true while `Uses64BitFramePtr` is false.
