# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVVSETVLIInfoAnalysis.h

Source group: `group-006577-9136de7d76be`
Grouped report: `Docs/researches/groups/group-006577-9136de7d76be_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVSETVLIInfoAnalysis.h`
Purpose: declarations and core data structures for VSETVLI state analysis.

Important symbols/configuration:
- `DemandedFields`: lattice of which VL/VTYPE properties must be preserved.
  - VL: `VLAny`, `VLZeroness`.
  - VTYPE: graded `SEW`, graded `LMUL`, `SEWLMULRatio`, `TailPolicy`, `MaskPolicy`, `VILL`, `TWiden`, `AltFmt`.
  - helpers: `usedVTYPE`, `usedVL`, `demandVTYPE`, `demandVL`, `doUnion`, `all`.
- `VSETVLIInfo`: abstract state after a vector-config point.
  - AVL state variants: register-def (`VNInfo` + reg), immediate, VLMAX, unknown.
  - VTYPE fields: `VLMul`, `SEW`, `TailAgnostic`, `MaskAgnostic`, `SEWLMULRatioOnly`, `AltFmt`, `TWiden`.
  - major operations: `hasSameAVL`, `hasSameVLMAX`, `hasCompatibleVTYPE`, `isCompatible`, `intersect`, `encodeVTYPE`, `hasNonZeroAVL`.
- `RISCVVSETVLIInfoAnalysis`: lightweight analysis wrapper storing `RISCVSubtarget*` and optional `LiveIntervals*`.

Dependencies:
- Pulls in `RISCV.h`, `RISCVSubtarget.h`, and codegen liveness infrastructure.
- `VSETVLIInfo` deliberately depends on `LiveIntervals` when available for precision, but degrades without it.

Integration role:
- Provides the state lattice and comparison primitives for passes that propagate or coalesce `vsetvli` state.
- `intersect()` is the merge operator for predecessor states; `isCompatible()` is the reuse test for an existing state versus an instruction’s requirements.

Risks:
- Union-backed AVL storage plus manual state tracking is compact but easy to misuse if invariants slip.
- Equality/compatibility semantics differ intentionally (`hasSameAVL`, `hasSameAVLLatticeValue`, `hasEquallyZeroAVL`); callers must choose correctly.
- `SEWLMULRatioOnly` state is a specialized optimization mode and narrows which queries are valid.

Study notes:
- Read this header before the `.cpp`; it defines the lattice vocabulary the implementation manipulates.
- The distinction between “exact AVL equality”, “same lattice value”, and “same zero/nonzero behavior” is central to later VSETVLI reuse decisions.
