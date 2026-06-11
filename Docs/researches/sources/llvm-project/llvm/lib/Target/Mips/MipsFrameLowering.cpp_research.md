# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsFrameLowering.cpp

Source group: `group-006534-5db26569cb3c`
Grouped report: `Docs/researches/groups/group-006534-5db26569cb3c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsFrameLowering.cpp`
- Purpose: provides shared frame-lowering utilities and dispatches to either MIPS16 or standard MIPS frame-lowering implementations.
- Important symbols/config: `create()` selects `createMips16FrameLowering()` vs `createMipsSEFrameLowering()`; `hasFPImpl()` requires a dedicated FP for disabled FP elimination, variable-sized allocas, frame-address use, or stack realignment; `hasBP()` is the var-sized-alloca plus realignment case.
- Dependencies/integration/risks: `estimateStackSize()` conservatively includes incoming fixed objects, all callee-saved spills, and `MachineFrameInfo`’s estimate to size large positive SP offsets; `eliminateCallFramePseudoInstr()` lowers `ADJCALLSTACKDOWN/UP` via `adjustStackPtr` when no reserved call frame exists. Study note: the file comment explains the backend’s “stack grows down, references use positive offsets after prologue” convention and why incoming-arg frame indices are kept negative until elimination.
