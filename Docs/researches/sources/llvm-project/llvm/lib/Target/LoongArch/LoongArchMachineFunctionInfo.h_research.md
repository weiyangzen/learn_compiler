# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchMachineFunctionInfo.h

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchMachineFunctionInfo.h`
Purpose: stores LoongArch-specific per-`MachineFunction` state not represented in generic LLVM structures.
Important symbols/configuration: varargs bookkeeping (`VarArgsFrameIndex`, `VarArgsSaveSize`), callee-saved stack size, spill slot for branch relaxation, `SExt32Registers` cache, and `JumpInfos` for `annotate-tablejump`.
Dependencies: `MachineFunctionInfo`, `MachineInstr`, `Register`, `SmallVector`, `DenseMap`-based `clone`.
Integration role: shared scratchpad for frame lowering, W-instruction optimization (`isSExt32Register`), and jump-table annotation logic.
Risks: `SExt32Registers` is linear searched with `is_contained`; fine for small sets but easy to misuse as authoritative data if not populated consistently. Accessors for `JumpInfos` lack bounds checks.
Study notes: this file explains how later MI passes can know a live-in/copy is already sign-extended without recomputing it from IR every time.
