# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchInstrInfo.cpp

Source group: `group-006522-b03a5e8ec4c5`
Grouped report: `Docs/researches/groups/group-006522-b03a5e8ec4c5_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchInstrInfo.cpp`
- Purpose: implements `LoongArchInstrInfo`, covering physical register copies, stack-slot loads/stores, constant materialization, branch analysis/insertion, scheduling safety, instruction sizing, and simple address-mode folding.
- Important symbols:
  - `DisableRelocSched`: hidden CLI flag controlling relocation-sensitive scheduling.
  - `copyPhysReg`: explicit copy selection for GPR, FPR32/64, CFR, LSX128, LASX256, and limited FPR->GPR cases.
  - `storeRegToStackSlot` / `loadRegFromStackSlot`: choose scalar/FP/vector/CFR opcodes by register class and attach `MachineMemOperand`.
  - `isLoadFromStackSlot` / `isStoreToStackSlot`: pattern recognizers limited to frame-index + zero-offset forms.
  - `movImm`: materializes integers from `LoongArchMatInt::generateInstSeq`, including `LU12I_W`, `ADDI_W`, `ORI`, `LU32I_D`, `LU52I_D`, `BSTRINS_D`.
  - Branch machinery: `analyzeBranch`, `insertBranch`, `removeBranch`, `insertIndirectBranch`, `reverseBranchCondition`, `isBranchOffsetInRange`.
  - Scheduling control: `isSafeToMove` and `isSchedulingBoundary` enforce psABI/linker-relaxation ordering around relocation-bearing sequences.
  - Address folding: `canFoldIntoAddrMode` and `emitLdStWithAddr`.
- Dependencies/configuration:
  - Uses `LoongArchMachineFunctionInfo`, `LoongArchRegisterInfo`, `LoongArchSubtarget`, `LoongArchMatInt`, `RegisterScavenger`, `StackMaps`, `MCInstBuilder`, and relocation flags from `LoongArchII`.
  - Behavior depends on subtarget features like `FeatureRelax`, `Feature32S`, `UAL`, and 32/64-bit mode.
- Integration role: this is the machine-instruction layer beneath DAG selection. It connects generated opcodes with prologue/epilogue logic, branch relaxation, scheduler constraints, and post-isel MIR transforms.
- Risks:
  - `copyPhysReg` is intentionally incomplete and ends in `llvm_unreachable` for unsupported cross-class copies.
  - Relocation scheduling rules are subtle; `isSafeToMove` encodes ABI/linker constraints manually and is easy to desynchronize from psABI updates.
  - `insertIndirectBranch` assumes signed 32-bit branch offsets and uses a fixed spill fallback register (`R20`) if scavenging fails.
  - Stack-slot recognizers only accept zero displacement, so nearby canonicalization changes can disable fold/recognition.
- Study notes:
  - Read `isSafeToMove` carefully; it is the densest ABI-sensitive logic in the file.
  - `movImm` is the entry point for understanding constant synthesis; pair it with `LoongArchMatInt`.
  - `canFoldIntoAddrMode` reveals exactly which memory opcodes accept which immediate shapes.
