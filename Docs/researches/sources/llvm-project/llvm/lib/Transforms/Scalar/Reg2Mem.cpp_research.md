# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/Reg2Mem.cpp

Source group: `group-006682-e91d2e01fe82`
Grouped report: `Docs/researches/groups/group-006682-e91d2e01fe82_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/Reg2Mem.cpp`
- Purpose: implements the classic “reg2mem” lowering, effectively the inverse of mem2reg. It demotes SSA registers and PHIs into stack slots to make CFG surgery and structurally simple IR easier.

- Important symbols/configuration:
  - `valueEscapes`: marks instructions whose uses cross a basic block boundary or feed a `PHINode`; only sized types are eligible.
  - `runPass`: inserts a sentinel `BitCastInst` named `"reg2mem alloca point"` in the entry block, demotes escaped instructions with `DemoteRegToStack`, then demotes all PHIs with `DemotePHIToStack`.
  - Statistics: `NumRegsDemoted`, `NumPhisDemoted`.

- Dependencies:
  - Requires `SplitAllCriticalEdges` before demotion so PHI lowering has safe edge structure.
  - Uses `DominatorTree` and `LoopInfo` analysis handles only to support critical-edge splitting.
  - Depends on `Transforms/Utils` helpers for the actual demotion logic.

- Integration role:
  - `RegToMemPass::run` is the new PM entry; `RegToMemWrapperPass` is the legacy wrapper.
  - The pass preserves CFG-oriented analyses only after updating critical edges; actual SSA form is intentionally destroyed.

- Risks:
  - It is intentionally broad and lossy: once applied, IR quality drops and optimization opportunities disappear until a later mem2reg/promotion pass.
  - Entry-block structure is assumed to be normal (`pred_empty(entry)`).
  - Existing entry-block allocas are preserved, but all other escaping SSA defs become memory traffic.
  - `runPass` always returns `true`, so this is best treated as a forcing transform, not an opportunistic optimization.

- Study notes:
  - The fake bitcast insertion point is just a stable marker so newly created allocas stay grouped at the top of the entry block.
  - “Escapes” here means “not local to one block / PHI-safe”, not language-level escape analysis.
