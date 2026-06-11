# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfo.h

Source group: `group-006566-c0bc0cdff9ea`
Grouped report: `Docs/researches/groups/group-006566-c0bc0cdff9ea_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfo.h`

- Purpose: declaration surface for the RISC-V `TargetInstrInfo` specialization and related backend-level enums/helpers used by passes operating on machine instructions.
- Important symbols and configuration:
  - `isShifted359` is a small utility for recognizing constants of the form `3/5/9 << shift`, used by `mulImm`-style strength reduction.
  - Defines backend-specific machine-mem target flags `MONontemporalBit0` and `MONontemporalBit1`.
  - `RISCVCC::CondCode` plus `getInverseBranchCondition`, `getInverseBranchOpcode`, and `getBrCond` centralize branch-condition modeling.
  - `RISCVMachineCombinerPattern` enumerates the backend-specific combiner patterns starting at `MachineCombinerPattern::TARGET_PATTERN_START`.
- `RISCVInstrInfo` interface shape:
  - Exposes standard `TargetInstrInfo` overrides for stack-slot identification, register copies, memory folding, branch analysis/editing, select optimization, instruction sizing, verification, outlining, reassociation/combining, address-mode folding, memory clustering, pipelining, and commuting/simplification.
  - Adds RISC-V-specific helpers not in the base API such as `movImm`, `mulImm`, `isVRegCopy`, `requiresNTLHint`, `isPairableLdStInstOpc`, `isLdStSafeToPair`, `getCondFromBranchOpc`, `evaluateCondBranch`, and `isFromLoadImm`.
  - Keeps `STI` and an owned `RISCVRegisterInfo RegInfo`, showing that most decisions are subtarget- and register-layout-dependent.
- RVV and pseudo metadata exposure:
  - `RISCV` namespace declares helpers like `isRVVSpill`, `isVectorCopy`, `isRVVSpillForZvlsseg`, `getVectorLowDemandedScalarBits`, `getRVVMCOpcode`, `getDestLog2EEW`, and `isVLKnownLE`.
  - `VLMaxSentinel = -1` is the ABI/codegen convention for “AVL means VLMAX” in vector pseudos.
  - `RISCVVPseudosTable::PseudoInfo` and `RISCVMaskedPseudoInfo` describe generated searchable-table metadata connecting RVV pseudos to base instructions and masked/unmasked forms.
- Integration role:
  - This header is the contract consumed by the RISC-V backend implementation and by generic LLVM codegen passes that need target hooks.
  - It also documents which backend services are intended for reuse across the target, especially branch-condition utilities, RVV pseudo translation, and MIR serialization helpers.
- Risks:
  - The class surface is broad; invariants are enforced mostly in the `.cpp`, so callers depend on correct operand ordering, register classes, and subtarget gating.
  - Several helpers are RVV-specific but exposed at namespace scope; misuse outside SSA or with non-pseudo opcodes could give wrong answers if callers ignore the documented assumptions.
- Study notes:
  - Read this header as an index to backend responsibilities rather than implementation detail.
  - The most important clusters are: branch/CFG hooks, RVV helpers, combiner/reassociation hooks, outlining hooks, and memory/address-mode helpers.
  - The generated includes (`RISCVGenInstrInfo.inc`, `RISCVGenRegisterInfo.inc`, searchable-table declarations) are foundational: much of the `.cpp` logic relies on those generated opcode/operand/property tables rather than handwritten switch coverage alone.
