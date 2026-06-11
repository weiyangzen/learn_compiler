# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVCodeGenPrepare.cpp

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVCodeGenPrepare.cpp`
- Purpose: target-specific IR cleanup/preparation before SelectionDAG, mainly to avoid poor RVV lowering patterns and expose better scalar/immediate forms.
- Important symbols: `RISCVCodeGenPrepare`, legacy/new pass wrappers, and transforms in `visitAnd`, `widenVPMerge`, `visitIntrinsicInst`, `expandMulReduction`, `expandVPStrideLoad`.
- Dependencies: `InstVisitor`, `PatternMatch`, `IRBuilder`, `DominatorTree`, `ValueTracking`, `RISCVSubtarget`, vector/reduction intrinsics.
- Integration role: runs before instruction selection to reshape IR into forms the RISC-V backend lowers better, especially around RVV mask merges, reductions, and zero-stride vector loads.
- Risks: transforms are profitability- and legality-sensitive. `widenVPMerge` mutates loop-carried PHI cycles; `expandMulReduction` assumes power-of-two decomposition and exact/known VLEN cases; `expandVPStrideLoad` requires known-nonzero VL.
- Study notes: this pass is strongly RVV-focused. The most interesting patterns are “widen i1 mask work to i8 to simplify lowering” and “turn scalar loop-carried reduction state into vector-carried state to avoid scalar/vector crossings.”
