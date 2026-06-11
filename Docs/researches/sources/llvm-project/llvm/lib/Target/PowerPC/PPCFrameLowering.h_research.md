# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCFrameLowering.h

Source group: `group-006547-3704a54b826d`
Grouped report: `Docs/researches/groups/group-006547-3704a54b826d_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCFrameLowering.h`
- Purpose: declares `PPCFrameLowering`, the PowerPC specialization of `TargetFrameLowering`.
- Important symbols:
  - Cached ABI layout constants: `ReturnSaveOffset`, `TOCSaveOffset`, `FramePointerSaveOffset`, `LinkageSize`, `BasePointerSaveOffset`, `CRSaveOffset`.
  - Public API mirrors the implementation file: frame layout, prologue/epilogue emission, probing, callee-save handling, shrink-wrap queries, spill-slot accessors.
  - Internal helpers: `findScratchRegister`, `twoUniqueScratchRegsRequired`, `createTailCallBranchInstr`, `stackUpdateCanBeMoved`.
  - Mutable state: `VSRContainingGPRs`, used to map one/two spilled GPRs into a VSR.
- Dependencies:
  - Inherits from `TargetFrameLowering`; depends on `PPCSubtarget` and LLVM codegen frame/scavenger interfaces.
- Integration role:
  - Defines the contract the rest of the PowerPC backend uses for stack layout and callee-save emission.
- Risks:
  - The `mutable DenseMap` is explicitly called out by the in-file TODO; object state leaks across logically const methods and deserves care if reuse/threading assumptions change.
- Study notes:
  - The header usefully shows the class surface area: frame lowering here is responsible not just for stack adjustment but for tail-call branch materialization and nonstandard spill strategies.
