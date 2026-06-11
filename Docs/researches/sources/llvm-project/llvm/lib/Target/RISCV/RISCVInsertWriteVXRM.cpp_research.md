# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInsertWriteVXRM.cpp

Source group: `group-006565-d82b6f9f487e`
Grouped report: `Docs/researches/groups/group-006565-d82b6f9f487e_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInsertWriteVXRM.cpp`
- Purpose: machine-function pass that inserts writes to the `VXRM` CSR for vector fixed-point instructions requiring specific rounding modes.
- Important symbols: `VXRMInfo`, `BlockData`, `RISCVInsertWriteVXRM`, methods `computeVXRMChanges`, `computeAvailable`, `computeAnticipated`, `emitWriteVXRM`.
- Algorithm: phase 1 records per-block uses/outputs of `VXRM`; phase 2 performs forward dataflow for available `VXRM`; phase 3 performs backward dataflow for anticipated `VXRM`; phase 4 inserts `WriteVXRMImm` at points where anticipated state is not available. `VXRMInfo::intersectAnticipated` is relaxed when `hasVXRMPipelineFlush()` is true to enable profitable speculative hoisting.
- Dependencies: uses `RISCVII::getVXRMOpNum`, `RISCVInstrInfo::ignoresVXRM`, `RISCVSubtarget::hasVInstructions()` and `hasVXRMPipelineFlush()`, plus machine CFG traversal.
- Integration role: analogous to the FRM pass, but for fixed-point vector rounding. It translates per-instruction encoded VXRM operands into explicit CSR maintenance in emitted machine code.
- Risks: the pass intentionally does not split critical edges, so redundant writes remain possible. Unknown effects from calls/inline asm/explicit CSR writes force conservative states. Any instruction that uses VXRM without proper descriptor metadata bypasses the analysis.
- Study notes: `VXRMInfo` has three states: uninitialized, static imm, unknown. The availability/anticipation split is the key design choice; it tries to place writes as early as profitable but as late as necessary inside blocks.
