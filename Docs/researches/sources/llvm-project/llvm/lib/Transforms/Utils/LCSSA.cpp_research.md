# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LCSSA.cpp

Source group: `group-006690-9156fb01c5c2`
Grouped report: `Docs/researches/groups/group-006690-9156fb01c5c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LCSSA.cpp`
Purpose: converts loops into loop-closed SSA form by inserting exit PHIs for values used outside their defining loop.

Important symbols/configuration:
- Public helpers: `formLCSSAForInstructions`, `formLCSSA`, `formLCSSARecursively`.
- Core implementation: `formLCSSAForInstructionsImpl`, `formLCSSAImpl`, `computeBlocksDominatingExits`.
- Legacy PM wrapper: `LCSSAWrapperPass`; new PM entry: `LCSSAPass::run`.
- Stats/flags: `NumLCSSA`, `VerifyLoopLCSSAFlag` and `VerifyLoopLCSSA`.

Dependencies:
- Dominator tree, loop info, scalar evolution, alias-analysis preservation declarations, branch probability, memory SSA, `SSAUpdater`, `PredIteratorCache`, debug-info helpers.

Integration role:
- Foundational normalization pass for many loop transforms.
- Preserves CFG shape while repairing SSA at loop exits, making downstream loop transforms simpler and more uniform.

Risks:
- PHI insertion across disjoint loops and imperfect `LoopSimplify` cases is subtle; the file explicitly post-processes PHIs inserted into other loop headers.
- Token-typed values are intentionally skipped because PHIs cannot carry them; EH-heavy IR can expose these edge cases.
- Debug-value rewriting and unreachable-block poisoning are easy to overlook in refactors.

Study notes:
- The optimization relies on dominance pruning: only blocks dominating exits are scanned, which is an important compile-time design point.
- `SSAUpdater` handles general outside-loop rewrites, but explicit exit-block rewrites are needed because same-block PHI use cases are special.
- Legacy and new PM code both preserve CFG-centric analyses; that reflects the pass’s “SSA shape only” contract.
