# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchISelLowering.h

Source group: `group-006522-b03a5e8ec4c5`
Grouped report: `Docs/researches/groups/group-006522-b03a5e8ec4c5_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchISelLowering.h`
- Purpose: declares `LoongArchTargetLowering`, the LoongArch `TargetLowering` specialization that turns legalized LLVM IR/SelectionDAG operations into LoongArch-specific DAG nodes, call sequences, addressing forms, atomics, and vector/legalization behavior.
- Important symbols:
  - Core overrides: `LowerOperation`, `ReplaceNodeResults`, `PerformDAGCombine`.
  - ABI/call lowering: `LowerFormalArguments`, `CanLowerReturn`, `LowerReturn`, `LowerCall`, `getRegisterTypeForCallingConv`, `getNumRegistersForCallingConv`, `splitValueIntoRegisterParts`, `joinRegisterPartsIntoValue`.
  - Atomic policy/hooks: `shouldExpandAtomicRMWInIR`, `emitExpandAtomicRMW`, masked atomic intrinsic emitters, cmpxchg expansion hooks, `getExtendForAtomicOps`, `getExtendForAtomicCmpSwapArg`.
  - Address/TLS helpers: `getAddr`, `getStaticTLSAddr`, `getDynamicTLSAddr`, `getTLSDescAddr`, plus lowering helpers for globals, block addresses, jump tables, constant pools.
  - Legalization/cost hooks: immediates, addressing modes, misaligned memory, `isFMAFasterThanFMulAndFAdd`, `isFsqrtCheap`, reciprocal/sqrt estimates, vector extraction/scalarization, known-bits simplification.
  - Inline asm integration: constraint classification, mem constraints, register mapping, operand lowering.
- Dependencies/configuration:
  - Includes `LoongArch.h`, `CallingConvLower.h`, `SelectionDAG*.h`, `TargetLowering.h`.
  - Strongly parameterized by `LoongArchSubtarget`, `LoongArchABI::ABI`, `CodeModel::Model`, `CallingConv::ID`, and LLVM atomic/order types.
- Integration role: this is the main contract between generic LLVM DAG legalization and the LoongArch backend. The private helper list shows the backend handles many target-specific opcodes via per-node lowering rather than only TableGen patterns.
- Risks:
  - Very large override surface; correctness depends on consistent interactions between ABI, TLS mode, code model, atomics, and vector legality.
  - Several methods affect codegen legality and profitability simultaneously (`isLegalAddressingMode`, immediate legality, libcall extension rules), so small changes can cause selection regressions.
  - Tail-call, exception register, and inline-asm hooks are easy places for ABI drift.
- Study notes:
  - Read the `.cpp` alongside this header by grouping methods into: call lowering, address/TLS lowering, atomic expansion, vector lowering, asm constraints.
  - The private `lower*` helpers imply `LowerOperation` is probably a large dispatcher; mapping each helper to the corresponding `ISD` opcode is the fastest way to understand backend coverage.
