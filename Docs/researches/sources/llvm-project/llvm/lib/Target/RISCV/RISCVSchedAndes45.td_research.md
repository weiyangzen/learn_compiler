# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedAndes45.td

Source group: `group-006574-553f6b7ee259`
Grouped report: `Docs/researches/groups/group-006574-553f6b7ee259_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedAndes45.td`
- Purpose: TableGen scheduling model for Andes 45 RISC-V cores, covering scalar integer/FP pipelines plus a detailed RVV vector pipeline model. It defines both machine-level constants (`Andes45VLEN`, `Andes45DLEN`, bus widths) and per-instruction `WriteRes`/`ReadAdvance` behavior.
- Important symbols/configuration: `Andes45Model` sets an in-order, 2-issue machine with `LoadLatency = 2`, `MispredictPenalty = 5`, `CompleteModel = 0`. Resource inventory is explicit: scalar `Andes45ALU/MDU/LSU/CSR/FM*` plus vector `VALU/VMAC/VFDIV/VPERMUT/VMASK/VLSU`.
- Vector modeling is formula-heavy. Helper classes such as `Andes45GetCyclesLoadStore`, `Andes45GetCyclesDefault`, `Andes45GetCyclesWidening/Narrowing`, `Andes45GetCyclesDiv`, and reduction helpers derive occupancy/latency from LMUL, SEW, `VLEN/DLEN`, and memory width. Worst-case tagging is centralized in `Andes45IsWorstCaseMX` and `Andes45IsWorstCaseMXSEW`.
- Dependencies: relies heavily on shared RISCV scheduling infrastructure not shown here: `LargestLMUL`, `SmallestSEW`, `SchedMxList*`, `SchedSEWSet`, `LMULWriteResMX`, `LMULSEWWriteResMXSEW`, `LMULReadAdvance*`, and `UnsupportedSched*` multiclasses. Scalar `Write*`/`Read*` names also come from common RISCV schedule definitions.
- Integration role: this file feeds LLVM’s scheduler and itinerary-like cost model for Andes45-specific codegen. The large RVV section is the main backend integration point; it supplies per-op occupancy for vector loads/stores, arithmetic, reductions, masks, permutations, widening/narrowing ops, and vendor extension support decisions via unsupported markers.
- Risks: several comments admit approximation gaps (`FIXME` for widening differences under fractional LMUL, TODOs for `viota/vid`, gather/compress/permutation modeling). Some latencies assume worst-case memory behavior (`VLSU_MEM_LATENCY = 13`) and hard-coded widths; mismatches with real hardware variants would skew scheduling. `CompleteModel = 0` also signals partial coverage.
- Study notes: compare scalar sections first, then trace the vector helper formulas into each `foreach` block. The vector model is organized by RVV ISA chapter numbers (configuration, load/store, integer, fixed-point, FP, reduction, mask, permutation), which makes cross-referencing easier.
