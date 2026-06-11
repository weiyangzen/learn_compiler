# Research: sources/llvm-project/llvm/lib/Target/VE/VECustomDAG.h

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VECustomDAG.h`
Purpose: public helper API for VE-specific SelectionDAG construction and vector legalization.

Important symbols/configuration:
- Declares all classifier helpers from the `.cpp`.
- Documents VE’s two-stage vector lowering model:
  1. VP/standard vector nodes lowered to VVP nodes with mask + AVL.
  2. VVP legalized so AVL counts 64-bit chunks, wrapped in `LEGALAVL`.
- Defines `Packing` (`Normal`, `Dense`), `PackElem` (`Lo`, `Hi`), and `VETargetMasks`.
- `VECustomDAG` wraps `SelectionDAG` and `SDLoc`, providing typed `getNode` overloads, mask/broadcast builders, packing helpers, split-address helpers, and reduction builder.

Dependencies/integration:
- Includes `VE.h`, `VEISelLowering.h`, `SelectionDAG.h`, `TargetLowering.h`.
- Shared utility abstraction used from lowering/legalization code.

Risks/study notes:
- This header codifies backend invariants in comments; it is the clearest place to understand why packed vectors require AVL reinterpretation.
- `PackElem` comments imply bit-lane semantics that matter for packed 32-bit element handling elsewhere.
