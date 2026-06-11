# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVRegisterBankInfo.cpp

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVRegisterBankInfo.cpp`
- Purpose: RISC-V GlobalISel register-bank assignment logic for GPR, FPR, and vector banks.
- Important symbols/configuration: static `PartMappings`/`ValueMappings` define bank/size combinations; `getInstrMapping` is the core dispatcher; helpers `hasFPConstraints`, `onlyUsesFP`, `onlyDefinesFP`, and `anyUseOnlyUseFP` infer FP bank pressure from use/def context.
- Dependencies: generated `RISCVGenRegisterBank.inc`, `RISCVSubtarget`, `MachineRegisterInfo`, `TargetRegisterInfo`, and `RISCVVIntrinsicsTable`. Bank decisions depend on `XLen`, D-extension availability, vector type sizes, and opcode semantics.
- Integration role: tells GlobalISel which bank each generic operand/result should inhabit before selection. It contains many target-specific heuristics: map scalar FP-like ops to FPR, prefer FPR64 for RV32 64-bit scalar loads/stores/merge/unmerge/splat, and map RVV values to `VRB` by minimum known size/LMUL bucket.
- Risks: heuristics infer floating-point intent from surrounding uses/defs, which is pragmatic but not structurally guaranteed. That can create brittle behavior around copies/bitcasts or newly added opcodes. Vector bank mapping only supports fixed buckets up to 512 bits here, so future RVV type growth may need new mappings.
- Study notes: `getInstrMapping` is the central study target. The default case maps scalars to GPR unless the opcode/type explicitly suggests FPR/VRB, so understanding special cases for loads/stores/select/intrinsics explains most bank behavior.
