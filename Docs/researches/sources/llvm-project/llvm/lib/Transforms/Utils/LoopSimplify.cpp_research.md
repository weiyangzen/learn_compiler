# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LoopSimplify.cpp

Source group: `group-006692-8fc4e2a609ba`
Grouped report: `Docs/researches/groups/group-006692-8fc4e2a609ba_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopSimplify.cpp`
- **Purpose:** Canonicalizes natural loops into LLVM “loop simplify” form: single preheader, dedicated exits, and a unique backedge/latch when possible.
- **Key symbols:** Public utilities are `InsertPreheaderForLoop()` and `simplifyLoop()`. Core internal routines are `simplifyOneLoop()`, `separateNestedLoop()`, `insertUniqueBackedgeBlock()`, `findPHIToPartitionLoops()`, `formDedicatedExitBlocks(...)` usage, and `placeSplitBlockCarefully()`.
- **Configuration/statistics:** `DEBUG_TYPE "loop-simplify"` and `NumNested` track nested-loop splitting. The file also defines both legacy PM (`LoopSimplify` `FunctionPass`) and new PM (`LoopSimplifyPass::run`) integration.
- **Dependencies:** Uses `LoopInfo`, `DominatorTree`, optional `ScalarEvolution`, `AssumptionCache`, optional `MemorySSAUpdater`, alias-analysis wrappers, branch probability preservation, and LCSSA helpers.
- **Integration role:** This is foundational canonicalization that many loop transforms assume beforehand. It preserves/repairs analysis state while restructuring CFG, and is explicitly reused after aggressive transforms that may break simplify form.
- **Notable mechanics:** It removes dead out-of-loop predecessors to inner blocks, resolves `br i1 undef` exiting conditions toward loop exit, inserts preheaders, forms dedicated exits, splits nested loops when PHIs reveal an inner/outer partition, or synthesizes a `.backedge` block to force a single backedge.
- **Pass-preservation behavior:** The legacy pass preserves many analyses, including AA wrappers, `ScalarEvolution`, `BranchProbabilityInfo`, `MemorySSA`, and LCSSA when requested. The new PM version deliberately does not preserve LCSSA.
- **Risks/study notes:** Indirect branches and convergent calls are hard blockers for some transforms. Nested-loop separation is structurally invasive and relies on PHI shape plus dominance. Multiple places assume preserved LCSSA or repair it explicitly; callers that disable LCSSA preservation must understand the downstream impact.
