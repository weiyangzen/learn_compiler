# Research: sources/llvm-project/llvm/lib/Target/X86/X86FastTileConfig.cpp

Source group: `group-006615-7c974b242812`
Grouped report: `Docs/researches/groups/group-006615-7c974b242812_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86FastTileConfig.cpp`
- Purpose: post-register-allocation companion to pre-tile-config. It fills the tile configuration memory image with the actual row/column shape of allocated physical `TMM` registers before each `PLDTILECFGV`.
- Scope is intentionally narrow: only runs for `X86MachineFunctionInfo::getAMXProgModel() == ManagedRA`; requires `NoPHIs`; legacy pass preserves all analyses, while the new PM version returns preserved machine analyses plus CFG analyses.
- Main algorithm: `configBasicBlock()` walks each block in reverse, collects `(TMM index, ShapeT)` pairs from tile-defining pseudos, and when it hits `PLDTILECFGV` emits stores into the config stack slot for each pending tile’s `rows` and `colsb` fields, then clears the collected shapes.
- Important symbols and layout: `isTileDef()` recognizes AMX pseudos with row/col operands and either virtual TILE regs or physical `TMM0..TMM7`; `getTMMIndex()` maps physical tiles to config offsets. The hardcoded config layout matches the hardware tilecfg memory format: palette at byte 0, columns at offsets `16 + idx*2`, rows at `48 + idx`.
- Dependencies/integration: relies on `ShapeT`, `addFrameReference`, and the pre-pass having already allocated and initialized the tile config stack object and inserted `PLDTILECFGV`. This pass only materializes the final shape data; it does not move configs or repair liveness.
- Risks/oddities visible here: the row-store path builds an `IMPLICIT_DEF` on a subregister before `MOV8mr`, which looks unusual and depends on later interpretation of the row source. The file also notes a FIXME about virtual tile regs possibly remaining after Greedy RA, so matching both vregs and physregs is defensive.
- Study notes: compared with `X86FastPreTileConfig.cpp`, this file is much simpler: it finishes the protocol by encoding concrete hardware tile dimensions into memory immediately before the earlier-inserted config loads.
