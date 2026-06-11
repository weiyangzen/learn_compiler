# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineVectorOps.cpp

Source group: `group-006662-2f06d8df2d0d`
Grouped report: `Docs/researches/groups/group-006662-2f06d8df2d0d_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineVectorOps.cpp`
Purpose: InstCombine implementation for vector-element and vector-layout IR patterns, centered on `extractelement`, `insertelement`, `shufflevector`, plus some aggregate reconstruction via `insertvalue`/`extractvalue`. The file rewrites vector IR toward cheaper scalar forms, canonical shuffle forms, and aggregate reuse while trying to preserve poison/undef semantics and backend-friendly shapes.

Important symbols/configuration:
- `cheapToScalarize(Value *V, Value *EI)`: heuristic gate for sinking vector ops into scalar extracts; heavily uses one-use checks and constant-index knowledge.
- `InstCombinerImpl::visitExtractElementInst`, `visitInsertElementInst`, `visitShuffleVectorInst`, `visitInsertValueInst`: main entry points for opcode-specific combines.
- `scalarizePHI`: replaces vector PHIs feeding constant-index extracts with scalar PHIs when the recurrence is cheap to scalarize.
- `foldBitcastExtElt`, `foldTruncShuffle`, `foldTruncInsEltPair`, `narrowInsElt`: endian- and bitwidth-aware bitcast/truncation canonicalizations.
- Shuffle builders/analyzers: `collectSingleShuffleElements`, `collectShuffleElements`, `foldSelectShuffle`, `foldIdentityExtractShuffle`, `foldShuffleWithInsert`, `foldIdentityPaddedShuffles`, `simplifyBinOpSplats`.
- Aggregate reuse path: `foldAggregateConstructionIntoAggregateReuse` plus `STATISTIC(NumAggregateReconstructionsSimplified, ...)`.
- Canonical index normalization: `getPreferredVectorIndex` rewrites vector indices to `i64` for better CSE.

Dependencies:
- LLVM IR and pattern infrastructure: `PatternMatch`, `Instruction`, `Instructions`, `Constants`, `VectorType`, `PHINode`, `IRBuilder`.
- Analysis helpers: `simplifyExtractElementInst`, `simplifyInsertElementInst`, `simplifyShuffleVectorInst`, `SimplifyDemandedVectorElts`, `findScalarElement`, `isSafeToSpeculativelyExecuteWithVariableReplaced`, `isKnownNeverNaN`.
- Target/data-layout sensitivity comes from `DL.isBigEndian()`, primitive bit sizes, and legality assumptions around shuffle lowering.
- Uses InstCombine worklist/update machinery (`replaceInstUsesWith`, `replaceOperand`, `InsertNewInstWith`, `addToWorklist`, `foldOpIntoPhi`, `FoldOpIntoSelect`).

Integration role:
- This is the vector-specialized canonicalization layer inside InstCombine. It runs after generic simplification queries and before later passes/backend lowering, trying to reduce IR to simpler scalar or canonical vector forms.
- It cooperates closely with demanded-elements simplification: many transforms defer until after `SimplifyDemandedVectorElts()` to avoid losing flags or undef/poison information.
- The file also bridges vector and aggregate optimization domains by recognizing `insertvalue` chains that merely reconstruct previously extracted aggregate pieces.

Risks:
- Correctness is highly sensitive to poison/undef/UB semantics; many transforms explicitly bail on div/rem/shift, speculative execution, NaN-preservation, or invalid vector indices.
- Endianness matters in bitcast/extract and truncation combines; wrong lane interpretation would silently miscompile.
- Profitability is heuristic rather than cost-model driven. Comments repeatedly note possible instruction-count growth or backend-lowering uncertainty.
- Many transforms are fixed-vector-only; scalable vectors are often rejected because element counts are not compile-time known.
- Some loop/block-placement constraints are conservative and exist to avoid infinite combine loops or sinking scalar work into worse locations.

Study notes:
- Read the file by opcode family: `extractelement` combines first, then `insertvalue`, `insertelement`, and finally `shufflevector`.
- Watch recurring guard patterns: one-use checks, constant-index checks, same-basic-block constraints, and explicit `poison`/`undef` handling.
- Shuffle logic is split between mask recognition, mask synthesis, and legality/profitability filters; understanding `isSelect()`, identity-with-extract/padding, splat masks, and unary mask creation is key.
- The aggregate-reuse routine is unusually control-flow aware for InstCombine: it traces `insertvalue` chains, tolerates limited PHI translation, may synthesize predecessor-local aggregates, and finally creates a merge PHI manually.
- Comments are important here: many explain why an apparently obvious fold is intentionally restricted because of backend quality or poison semantics.
