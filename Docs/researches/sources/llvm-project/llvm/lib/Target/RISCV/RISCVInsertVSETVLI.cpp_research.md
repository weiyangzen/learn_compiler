# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInsertVSETVLI.cpp

Source group: `group-006565-d82b6f9f487e`
Grouped report: `Docs/researches/groups/group-006565-d82b6f9f487e_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInsertVSETVLI.cpp`
- Purpose: major RVV state-materialization pass. It computes required `VL`/`VTYPE` state, inserts `VSETVLI`/`VSETIVLI`-family instructions, expands fault-only-first `vl` outputs to `PseudoReadVL`, and emits XSfmm `VSETTM`/`VSETTK` helpers.
- Important symbols: `RISCVInsertVSETVLI`, `BlockData`, `VSETVLIInfo`, `RISCVVSETVLIInfoAnalysis VIA`, stats `NumInsertedVSETVL` and `NumCoalescedVSETVL`, option `-riscv-insert-vsetvli-whole-vector-register-move-valid-vtype`, helpers `transferBefore`, `transferAfter`, `emitVSETVLIs`, `doPRE`, `coalesceVSETVLIs`, `insertReadVL`, `insertVSETMTK`.
- Algorithm: three explicit phases plus cleanup. Phase 1 computes per-block local effects; phase 2 runs forward dataflow to infer entry/exit RVV state; phase 3 inserts explicit configuration instructions. Afterwards it performs PRE-like hoisting, block-local coalescing/dead-store elimination, fault-first `vl` materialization, and XSfmm extra config insertion.
- Dependencies: depends on `RISCVSubtarget`, `RISCVVSETVLIInfoAnalysis`, `RISCVInstrInfo`, `RISCVII` TSFlags accessors, and optionally `LiveIntervals`/`SlotIndexes`/live debug analyses for precise AVL liveness and mutation of existing config instructions.
- Integration role: this is the core pass that turns abstract RVV requirements attached to pseudos into concrete hardware state management. Many downstream passes and encoders assume explicit `VL`/`VTYPE` defs/uses after this pass.
- Risks: correctness hinges on the abstract transfer functions matching every instruction that reads or mutates `VL`/`VTYPE`. The pass edits operands, moves defs, shrinks/splits live intervals, and reasons about PHI-provided AVL, so stale liveness or missing opcode classification would be dangerous. Several comments explicitly call out limitations around critical edges, SEW/LMUL-ratio-only states, and legality loops from `BUILD_VECTOR`.
- Study notes: read this with `RISCVInstrFormats*.td` and `RISCVVSETVLIInfoAnalysis` in mind; TSFlags-driven metadata is central. The most important conceptual split is between “required semantic state” and “compatible hardware state”, which explains why the pass can sometimes mutate or skip a `vsetvli` while preserving correctness.
