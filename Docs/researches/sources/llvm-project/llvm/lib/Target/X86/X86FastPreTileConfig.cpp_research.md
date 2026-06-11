# Research: sources/llvm-project/llvm/lib/Target/X86/X86FastPreTileConfig.cpp

Source group: `group-006615-7c974b242812`
Grouped report: `Docs/researches/groups/group-006615-7c974b242812_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86FastPreTileConfig.cpp`
- Purpose: pre-register-allocation AMX pass for the `ManagedRA` program model. It inserts `PLDTILECFGV` before groups of tile uses/defs, spills live-out tile virtual regs, reloads them with shape info, and rewrites tile PHIs into stack-address/shape PHIs plus tile loads.
- Core state: `X86FastPreTileConfigImpl` tracks machine context plus tile-specific bookkeeping: `CfgSS` for the tile-config stack object, `StackSlotForVirtReg` for tile spill slots, `MayLiveAcrossBlocks` for conservative liveness across configs/blocks, and `VisitedPHIs` to handle recursive/cyclic PHI conversion.
- CFG/SSA integration: `runOnMachineFunction()` asserts SSA, canonicalizes tile PHIs, processes blocks in reverse post-order, converts tile PHIs before configuring each block, and initializes the tile config stack contents only if changes were made. The pass uses both legacy and new PM entry points.
- PHI rewriting is a major feature: `convertPHI()` lowers a tile PHI into PHIs for row, col, and stack address, then emits `PTILELOADDV` from the merged address with explicit stride `64`. Recursive/circular tile PHIs are handled via `VisitedPHIs`; `canonicalizePHIs()` breaks same-block PHI dependencies first.
- Tile spill/reload model: `spill()` uses normal stack slot spills for tile vregs; `reload()` cannot use generic reload helpers because it must reconstruct shape-sensitive `PTILELOADDV` plus stride register and optionally fold away a copy-user. `mayLiveOut()` treats live-across-block or live-across-new-config tile values conservatively.
- Risks/edge cases: the pass relies on pseudo shape operands being operand 1/2, assumes AMX ABI volatility, and uses conservative `MayLiveAcrossBlocks` marking to avoid missed spills. Comments flag limitations: loop reasoning is weak, reloads are not merged per user block, debug values are not updated on spill, and `reload()` has a FIXME about parent block assumptions.
- Study notes: this file is the “shape-aware SSA normalization” stage for AMX before RA. The main logic is in `configBasicBlock()`, especially how reverse traversal decides config placement around calls, shape-def dominance, and spill/reload insertion.
