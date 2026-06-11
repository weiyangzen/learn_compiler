# Research: sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCRegisterBankInfo.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCRegisterBankInfo.cpp`
- Purpose: maps generic GlobalISel instructions and register classes onto PowerPC register banks, with special heuristics for FP/GPR/vector/CR placement.
- Important symbols: `getRegBankFromRegClass`, `getInstrMapping`, `hasFPConstraints`, `onlyUsesFP`, `onlyDefinesFP`, and the generated register-bank tables.
- Dependencies: generated `PPCGenRegisterBank.inc`, `PPCGenRegisterBankInfo.def`, generic machine-instr utilities, and target register info.
- Integration: this is the bank-selection policy between legalization and final selection. It chooses operand mappings for arithmetic, FP ops, loads/stores, casts, constants, and intrinsics.
- Risks: several areas are incomplete or heuristic-heavy. `isFPIntrinsic` is a TODO returning `false`; `G_INTRINSIC_W_SIDE_EFFECTS` builds an all-`nullptr` operand mapping placeholder; alternative mappings are unimplemented; `G_BITCAST` only distinguishes GPR vs vector banks, not FPR.
- Study notes: load/store bank choice uses dataflow heuristics, inspecting uses/defs to guess whether a memory op should land in FPRs. That is pragmatic but non-local, so it is worth tracing when studying unexpected bank assignments.
