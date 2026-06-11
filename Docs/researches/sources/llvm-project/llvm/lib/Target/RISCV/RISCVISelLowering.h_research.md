# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.h

Source group: `group-006565-d82b6f9f487e`
Grouped report: `Docs/researches/groups/group-006565-d82b6f9f487e_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.h`
- Purpose: declares `RISCVTargetLowering`, the central SelectionDAG lowering interface for the RISC-V backend. It owns target-specific legality, custom lowering, calling-convention lowering, atomic expansion, vector policy decisions, inline asm constraints, and several post-isel hooks.
- Important symbols: `RISCVTargetLowering`, many `override`s from `TargetLowering`, RVV helpers like `computeVLMax`, `computeVLMAXBounds`, `getM1VT`, register-part split/join hooks, and many `lower*` private helpers for individual DAG nodes. `RISCVVIntrinsicsTable::RISCVVIntrinsicInfo` plus `RISCVGenSearchableTables.inc` expose searchable intrinsic metadata.
- Configuration surface: behavior is heavily gated by `RISCVSubtarget` and by type/state objects such as `EVT`, `MVT`, `SelectionDAG`, `MachineFunction`, `AttributeList`, and `AtomicOrdering`. Several inline overrides encode backend policy directly, e.g. `preferZeroCompareBranch`, `supportKCFIBundles`, `getMaxSupportedInterleaveFactor`, jump-table handling, stack probing, and vector/store heuristics.
- Dependencies: includes `RISCV.h`, `RISCVCallingConv.h`, and LLVM codegen DAG/lowering headers. The class integrates with subtarget data, register info, machine mem operands, inline asm constraint parsing, and libcall/atomic lowering infrastructure.
- Integration role: this header is the contract between generic LLVM IR legalization/SelectionDAG code and RISC-V-specific lowering. Many later passes in this manifest rely on metadata conventions implied here, especially RVV state, CSR use, jump tables, KCFI, interleaving, and vector legality.
- Risks: this is a high-coupling surface. Small policy changes can affect legality, combine behavior, ABI lowering, atomics, or vector codegen globally. The large number of vector-specific hooks suggests subtle interactions between fixed-length vectors, scalable RVV containers, demand-bit reasoning, and custom node combines.
- Study notes: group methods by domain when reading implementation files: calling convention; memory/atomics; vector legality and RVV transforms; CSR/rounding; exception/KCFI; inline asm; DAG combines. The static RVV helpers and the `RISCVVIntrinsicsTable` namespace are likely anchor points for understanding vector lowering.
