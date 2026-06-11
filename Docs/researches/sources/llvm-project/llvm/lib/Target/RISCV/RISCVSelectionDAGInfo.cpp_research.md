# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSelectionDAGInfo.cpp

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSelectionDAGInfo.cpp`
Purpose: target-specific SelectionDAG utilities for RISC-V, currently focused on validating custom DAG nodes and lowering a vendor-specific memset optimization.

Important symbols/configuration: `verifyTargetNode` adds debug-only assertions for `TUPLE_EXTRACT`, `TUPLE_INSERT`, and `VDOT4*` nodes beyond generic generated checks. `EmitTargetCodeForMemset` recognizes vendor `Xqcilsm` and lowers eligible constant-size, 4-byte-aligned memsets to one to three `RISCVISD::QC_SETWMI` memory intrinsics.

Dependencies: uses `RISCVSubtarget` feature queries, generated node metadata from `RISCVGenSDNodeInfo.inc`, `SelectionDAG`, `MachineMemOperand`, and `RISCVISD` opcodes. Integration with subtarget is explicit through `hasVendorXqcilsm()`.

Integration role: sits between generic DAG expansion and RISC-V-specific lowering. The memset hook can replace target-independent lowering with a QC extension instruction sequence when legality and profitability conditions match.

Risks: the memset optimization is intentionally narrow: compile-time size only, alignment >= 4, size multiple of 4, and fewer than 48 words. The hardcoded splitting logic depends on instruction offset encoding limits; changing QC instruction semantics requires revisiting the 16/15/remaining partitioning. `AlwaysInline` is ignored.

Study notes: the interesting part is the shaped emission of `QC_SETWMI` with per-chunk `MachineMemOperand` offsets and `TokenFactor` chaining. The debug verifier also documents invariants for custom tuple and vector dot-product nodes.
