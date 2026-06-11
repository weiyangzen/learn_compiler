# Research: sources/llvm-project/llvm/lib/Transforms/AggressiveInstCombine/AggressiveInstCombine.cpp

Source group: `group-006641-4eeb1a50cde8`
Grouped report: `Docs/researches/groups/group-006641-4eeb1a50cde8_research.md`

## `sources/llvm-project/llvm/lib/Transforms/AggressiveInstCombine/AggressiveInstCombine.cpp`
- Purpose: main implementation of the aggressive instruction-combining function pass, focused on uncommon but profitable multi-instruction pattern rewrites.
- Important symbols: `foldSelectSplitCTTZ`, `foldSelectSplitCTLZ`, `foldGuardedFunnelShift`, `foldAnyOrAllBitsSet`, `tryToRecognizePopCount{,1,2n3}`, `tryToFPToSat`, `tryToRecognizeTableBasedCttz`, `tryToRecognizeTableBasedLog2`, `foldConsecutiveLoads`, `foldConsecutiveStores`, `foldPatternedLoads`, `StrNCmpInliner`, `foldMemChr`, `foldLibCalls`, `foldMulHigh`, `foldUnusualPatterns`, `runImpl`, `AggressiveInstCombinePass::run`.
- Dependencies: broad analysis stack (`AA`, `AC`, `DT`, `TTI`, `TLI`), IR pattern matching, constant folding, profile metadata utilities, `BasicBlockUtils`, `BuildLibCalls`, and the local `TruncInstCombine`.
- Integration role: this is the pass driver and pattern catalog. It mixes IR canonicalization, target-cost gating, CFG rewrites, library-call lowering, memory-combine transforms, and arithmetic idiom recognition, then cleans up dead instructions.
- Risks: many transforms rely on one-use, dominance, legality, or target-cost heuristics; mistakes here can cause poison/undef regressions, so several folds explicitly add `freeze`, preserve branch metadata, or skip small integer widths. `foldLibCalls()` must run last in the per-instruction sequence because it can erase the current instruction.
- Study notes: the file is best read in clusters: bit-twiddling idioms, table-recognition idioms, load/store combining, libc call inlining, and multiply-high recognition. The pass is intentionally conservative on legality and profitability.
