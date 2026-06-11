# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp/chunk-cbce566fa455-00001-of-00002_research.md` |
| 2 | 262144-275661 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp/chunk-cbce566fa455-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-cbce566fa455-00001-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp`

**Purpose:** Implements LLVM’s Loop Strength Reduction (LSR) scalar transform for induction-variable-derived expressions. The visible chunk covers most of the core solver pipeline: identifying IV users, modeling candidate formulas, costing them with target hooks, narrowing the search space, solving for a low-cost set of rewrites, expanding chosen SCEVs back into IR, and preserving some debug value information.

**Important configuration:** Hidden `cl::opt`s tune compile-time and profitability behavior, including `enable-lsr-phielim`, `lsr-insns-cost`, `lsr-exp-narrow`, `lsr-filter-same-scaled-reg`, `lsr-preferred-addressing-mode`, `lsr-complexity-limit`, `lsr-setupcost-depth-limit`, `lsr-drop-solution`, `lsr-enable-vscale-immediates`, `lsr-drop-scaled-reg-for-vscale`, and debug-only `stress-ivchain`. `MaxIVUsers` guards pathological compile time, while `MaxSCEVSalvageExpressionSize` limits debug-info SCEV salvage complexity.

**Core symbols:** `Immediate` represents fixed or scalable immediate offsets, including `vscale`-relative quantities. `Formula` models one way to satisfy an LSR use using base regs, scaled reg, global base, base offset, and unfolded offset. `LSRUse` groups fixups sharing an expression/use kind and owns candidate `Formulae`. `LSRFixup` records an instruction operand to rewrite, post-inc loops, and offset. `Cost` wraps `TargetTransformInfo::LSRCost` and rates formulas. `RegUseTracker` tracks reuse of SCEV “register” candidates across uses. `IVChain`/`IVInc` model profitable chains of IV increments. `LSRInstance` orchestrates the transformation.

**Dependencies:** The implementation is tightly coupled to LLVM analyses and utilities: `IVUsers`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `TargetLibraryInfo`, `TargetTransformInfo`, `SCEVExpander`, `MemorySSAUpdater`, loop utilities, CFG splitting helpers, debug metadata, and DWARF expression support. Target-specific legality/profitability is queried through TTI hooks such as addressing mode legality, indexed load/store support, scaling factor cost, register counts, hardware loop profitability, and compare folding.

**Integration role:** The legacy `LoopStrengthReduce` `LoopPass` declares required/preserved analyses and constructs `LSRInstance` per loop. The instance requires LoopSimplify form, skips overly large IV-user sets and non-innermost loops, optionally optimizes shadow IVs and loop terminating conditions, collects uses/formulas, solves, then rewrites IR with `SCEVExpander`. It may split critical edges, update `LoopInfo`/`DominatorTree`/`MemorySSA`, form LCSSA for inserted values, and delete dead instructions.

**Algorithm notes:** Formula generation includes initial SCEV decomposition, reassociation, combining loop-invariant regs, symbolic/global offsets, constant offsets, ICmp-zero scaling, stride scaling, truncation reuse, and cross-use constant-offset reuse. Search-space control is central: the code estimates formula-product complexity and applies multiple filters before recursive solving. The solver prefers formulas that reuse already selected registers, rates candidates incrementally, and can drop the chosen solution if baseline cost is better.

**Addressing and post-inc behavior:** `LSRUse::Address` relies on `isLegalAddressingMode` and per-instruction queries when enabled. ICmp-zero uses get special folding behavior for `-1` scales and immediates. Pre/post-indexed addressing affects formula cost, generation, fixup insertion position, and search pruning. `OptimizeLoopTermCond` can transform loop exits to post-increment IV use, while `OptimizeMax` rewrites certain max-derived loop trip comparisons back into signed/unsigned relational comparisons.

**Scalable vector support:** `Immediate` explicitly distinguishes fixed and scalable offsets and can materialize SCEVs involving `vscale`. Several paths reject incompatible fixed/scalable offset combinations or conservatively avoid scalable immediate support for unknown/void memory types and ICmp immediates.

**Debug-info handling:** The visible tail begins SCEV-based debug value salvage. `SCEVDbgValueBuilder` translates supported SCEV forms into DWARF expression ops and tracks location operands. `DVIRecoveryRec` caches pre-LSR debug variable state. Helpers update `DbgVariableRecord`s with either direct locations or `DIArgList`, restore pre-transform state on failed salvage, and cap expression complexity.

**Risks:** This file is compile-time sensitive: many heuristics exist to prevent combinatorial explosion. Correctness depends on SCEV expansion safety, dominance, post-inc normalization/denormalization, pointer base compatibility, scalable immediate compatibility, and target legality hooks. CFG edits around PHIs, landing pads, catchswitches, and critical edges are delicate. Cost-model inaccuracies can produce worse code, so baseline comparison and target hooks are important safeguards.

**Study notes:** Read `Formula` and `LSRUse` first; most later logic is candidate generation or filtering over those structures. Then trace `LSRInstance` constructor as the main pipeline. For target behavior, focus on `isAMCompletelyFolded`, `getScalingFactorCost`, and `Cost::RateFormula`. For IR mutation, study `Expand`, `RewriteForPHI`, `Rewrite`, and `ImplementSolution`.

### Chunk 2: `chunk-cbce566fa455-00002-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp`

This chunk covers the final orchestration of Loop Strength Reduction (LSR), with emphasis on preserving debug variable locations after LSR rewrites or removes induction-variable-related values.

Important symbols and flow:

- `DbgGatherSalvagableDVI(...)`: scans loop blocks for `DbgVariableRecord`s that are `dbg.value` or `dbg.assign`, skips kill locations, and caches location operands plus their `ScalarEvolution` SCEVs in `DVIRecoveryRec`.
- `SalvageDVI(...)`: rewrites debug locations when original location operands were optimized away. It builds new location op lists and DIExpression fragments using `SCEVDbgValueBuilder`.
- `DbgRewriteSalvageableDVIs(...)`: derives an iteration-count expression from the post-LSR induction PHI and applies salvage attempts to cached debug records.
- `GetInductionVariable(...)`: prefers PHI IVs created by `ScalarEvolutionExpander` via `LSRInstance::getScalarEvolutionIVs()`, falling back to affine PHIs in the loop header.
- `ReduceLoopStrength(...)`: central driver. It gathers debug salvage candidates, runs `LSRInstance`, deletes dead PHIs, optionally folds congruent IVs, rewrites loop exit values, then attempts debug salvage.
- `LoopStrengthReduce::runOnLoop(...)` and `LoopStrengthReducePass::run(...)`: legacy and new pass manager entry points.
- Pass registration uses `INITIALIZE_PASS_*` and declares dependencies on TTI, dominator tree, scalar evolution, IV users, loop info, and loop simplify.

Key configuration/controls visible here:

- `EnablePhiElim` gates congruent IV replacement.
- `UnusedIndVarInLoop` is passed to `rewriteLoopExitValues`.
- `MaxSCEVSalvageExpressionSize` bounds debug salvage expression complexity.
- `LLVM_ENABLE_ABI_BREAKING_CHECKS` enables `Rewriter.setDebugType(DEBUG_TYPE)`.

Dependencies and integration:

- Heavily depends on LLVM loop analyses: `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `IVUsers`, `TargetTransformInfo`, `TargetLibraryInfo`, `AssumptionCache`, and optionally `MemorySSA`.
- Uses `SCEVExpander` for IV rewriting and exit-value materialization.
- Uses `MemorySSAUpdater` when `MemorySSA` is available, preserving MemorySSA in the new PM result.
- Integrates with debug-info infrastructure through `DbgVariableRecord`, `DIExpression`, `DW_OP_LLVM_arg`, weak value handles, and recovery records.

Risks and edge cases:

- Debug salvage is intentionally conservative: any erased/undef SCEV operand, non-SCEVable type, oversized expression, non-affine IV, or missing suitable IV can abandon salvage.
- The location-op remapping logic depends on keeping `DW_OP_LLVM_arg` indices consistent after inserting the LSR induction variable at index 0.
- `GetInductionVariable` casts `WeakVH` entries from `getScalarEvolutionIVs()` to `PHINode`, relying on the stated invariant that generated IVs are PHIs.
- The final salvage loop iterates over `LI`, not just the current loop parameter, so the precise interaction with nested loops depends on `LoopInfo` contents visible outside this chunk.
- Salvage failure does not appear to mark the transform as changed or failed; it only affects debug preservation.

Study notes:

- The main optimization is performed by `LSRInstance`; this chunk mainly shows setup, cleanup, pass plumbing, and debug-info repair.
- Debug preservation works by caching original SCEVs before LSR mutates IR, then reconstructing variable locations afterward from a surviving induction variable plus either constant offsets or iteration-count expressions.
- Cleanup after LSR happens in several phases: dead PHI deletion, optional congruent IV folding, loop-exit value rewriting, and dead instruction deletion with MemorySSA updates when available.
