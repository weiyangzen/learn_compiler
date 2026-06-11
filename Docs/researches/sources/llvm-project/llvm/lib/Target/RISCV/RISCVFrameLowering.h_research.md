# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVFrameLowering.h

Source group: `group-006563-b5ebb9534e34`
Grouped report: `Docs/researches/groups/group-006563-b5ebb9534e34_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVFrameLowering.h`
- Purpose: declares the RISC-V frame-lowering interface and exposes the target-specific hooks used by LLVM’s generic frame lowering pipeline.
- Important symbols/config:
  - Public overrides cover the full lifecycle: initial CFA, prologue/epilogue emission, frame-index materialization, callee-save determination/spilling/restoring, call-frame pseudo elimination, shrink-wrapping, supported stack IDs, and inline stack probing.
  - `getStackSizeWithRVVPadding`, `getFirstSPAdjustAmount`, and `hasBP` show the major RISC-V-specific policy decisions exposed outside the `.cpp`.
  - `isStackIdSafeForLocalArea` explicitly rejects `TargetStackID::ScalableVector` for the preallocated local area.
- Dependencies visible here:
  - Inherits from `TargetFrameLowering`.
  - Stores `const RISCVSubtarget &STI`, so implementation decisions are subtarget-driven.
  - Uses `TypeSize`/`StackOffset`/`Align`/`MachineFunction`-level LLVM codegen types.
- Integration role:
  - Acts as the contract between generic LLVM PEI code and the RISC-V backend implementation in `RISCVFrameLowering.cpp`.
  - Private helpers indicate the main implementation structure: frame layout, RVV CFI emission, deallocation, RVV object offset assignment, and RVV probing.
- Risks / tricky areas:
  - The header exposes a wide surface; behavior changes in private helpers can affect many generic override entry points.
  - There is a declared template helper `emitCFIForCSI` with no visible definition in the provided code; likely defined elsewhere or unused here, so worth checking if researching link/ODR issues.
- Study notes:
  - Use this file as the map of responsibilities, then locate each override’s implementation in the `.cpp`.
  - The most important RISC-V-specific extensions surfaced here are RVV stack handling, split SP adjustment, and custom inline probing.
